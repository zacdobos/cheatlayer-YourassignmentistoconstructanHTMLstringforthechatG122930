# Building a Cross-Platform Granular Synthesis Plugin in 2026: Technology Research & Recommendations

**Product goal:** A granular synth/effect in the vein of Output Portal / Audio Damage Quanta, with a polished flat 2D UI in the Baby Audio style. Targets: VST3 + AU + AAX (+ CLAP) on macOS and Windows. Development will be heavily AI-assisted.

**TL;DR recommendation stack:** Build with **JUCE 8 (C++20, CMake)**; UI via **custom `juce::Graphics` + LookAndFeel drawn vector code** (not filmstrips; WebView as an optional prototyping path); DSP as a **framework-agnostic granular engine library with Catch2 tests**; repo structured like **Pamplejuce** (JUCE as submodule/CPM, pluginval + Catch2 in GitHub Actions matrix CI, macOS universal binary + notarization, Windows signing); **CLAP via `clap-juce-extensions`**, AAX added later via Avid developer enrollment + PACE signing.

---

## 1. Framework Choice

### 1.1 The contenders

| Framework | Language | Formats out of the box | License | Ecosystem / AI-assist | Verdict |
|---|---|---|---|---|---|
| **JUCE 8** | C++ | VST3, AU/AUv3, AAX, LV2, Standalone (CLAP via extension) | Dual: AGPLv3 or commercial tiers | Massive; dominant in industry and in LLM training data | **Recommended** |
| **iPlug2** | C++ | VST3, AU/AUv3, AAX, CLAP, WAM | Permissive zlib-like, free | Small community, sparse docs | Viable fallback, weaker ecosystem |
| **nih-plug** | Rust | VST3 (GPLv3-encumbered), CLAP only | ISC (framework) | Good but niche; **in maintenance mode** | Rejected for this product |
| **DPF** | C++ | LV2, VST2/3, CLAP, (AU recently) | ISC/permissive | Linux-centric, minimal widgets | Rejected |
| **Elementary Audio** | JS/C++ | Via its native runtime | Commercial | Declarative graph model | Rejected (poor granular fit) |
| **Cmajor** | Cmajor DSL | JIT / exports (incl. JUCE project) | Open-sourced (permissive) | Interesting but small, uncertain trajectory | Rejected as foundation |

**JUCE 8** is the industry default ("the 800 lb gorilla" — [KVR: iPlug2 vs JUCE](https://www.kvraudio.com/forum/viewtopic.php?t=565161)) and the only option here that ships VST3 + AU + AAX + LV2 first-party ([JUCE repo](https://github.com/juce-framework/JUCE)). It is dual-licensed **AGPLv3 or commercial** ([JUCE LICENSE.md](https://github.com/juce-framework/JUCE/blob/master/LICENSE.md)). The JUCE 8 EULA defines **Starter (free), Indie, and Pro** tiers with annual revenue/funding caps measured over the trailing 12 months, including donations and indirect revenue ([JUCE 8 EULA](https://juce.com/legal/juce-8-licence/), [forum: revenue limits](https://forum.juce.com/t/revenue-limits-for-juce-tiers/61058)). Community sources consistently report the free **Starter cap at ~US$20k/year** with **no splash screen required** in JUCE 8 ([HISE forum](https://forum.hise.audio/topic/14433/juce-8-starter-license-free-tier-hise-commercial-closed-source-license)); the Indie tier (historically ~$40–50/mo or a one-off perpetual option, cap US$500k) sits above that. juce.com blocks automated fetching, so **verify exact current figures at [juce.com/get-juce](https://juce.com/get-juce/) and the [EULA](https://juce.com/legal/juce-8-licence/) before release** — but the practical read is: you develop free, and only when the plugin earns beyond the Starter cap do you buy Indie (a trivial cost at that point). The AGPLv3 route is a non-starter for a closed-source commercial plugin (it would force source disclosure), but it's fine while prototyping.

**Why not the others:**

- **nih-plug** is elegant Rust ("JUCE without the boilerplate") but exports **only VST3 and CLAP** — no AU without a wrapper, no AAX — its VST3 export drags in **GPLv3** obligations via the VST3 bindings, and the README now states the project is **in maintenance mode**, pointing users to a community fork ([nih-plug README](https://github.com/robbert-vdh/nih-plug)). Missing AU alone kills it for a Logic-using customer base; maintenance mode kills it for long-term product support.
- **iPlug2** is genuinely attractive on paper: truly free, permissive zlib-like license (verified in [LICENSE.txt](https://github.com/iPlug2/iPlug2/blob/master/LICENSE.txt)), and it targets CLAP, VST3, AU/AUv3, AAX and Web Audio Modules ([iPlug2 repo](https://github.com/iplug2/iplug2), [WAC paper](https://webaudioconf.github.io/papers/iplug2-desktop-plug-in-framework-meets-web-audio-modules.pdf)). But the community, documentation, tutorials, hiring pool, and — importantly for AI-assisted development — the volume of iPlug2 code in LLM training corpora are all a fraction of JUCE's. When your co-developer is an AI assistant, JUCE's ubiquity is a concrete engineering advantage: the assistant has seen thousands of JUCE processors, APVTS patterns, and LookAndFeel overrides.
- **DPF** is a fine ISC-licensed framework strongest on Linux formats ([awesome-musicdsp](https://github.com/olilarkin/awesome-musicdsp)); its UI layer is minimal and AAX is absent. Not aligned with a polished commercial macOS/Windows product.
- **Elementary Audio** models DSP as a declarative functional graph — great for effects chains, a poor fit for a granular engine that needs an imperative per-sample grain scheduler spawning hundreds of stateful voices; plus commercial licensing and a small ecosystem.
- **Cmajor** (from JUCE's original author) is a genuinely interesting JIT DSP language, now open source with ongoing activity (including recent docs work aimed at AI-generated plugins), and it can export a JUCE project ([cmajor.dev](https://cmajor.dev/), [repo](https://github.com/cmajor-lang/cmajor)). But it remains a small-ecosystem bet with an uncertain commercial trajectory — fine for experiments, not for the foundation of a flagship product.

### 1.2 UI strategy: WebView vs. custom `juce::Graphics` vs. filmstrips

Baby Audio's look — flat, modern, illustration-quality 2D with subtle animation — is reportedly achieved with **JUCE plus a heavily custom UI layer**; there is no public confirmation of their exact stack (nothing authoritative surfaced in research; [KVR developer page](https://www.kvraudio.com/developer/baby-audio)), but nothing in their UIs requires anything beyond well-crafted vector drawing. That style is entirely achievable three ways:

**(a) Custom `juce::Graphics` + LookAndFeel (recommended).** Full vector drawing (paths, gradients, cached images), custom components for the waveform/grain visualizer, `LookAndFeel_V4` overrides for every widget. JUCE 8 significantly strengthened this path: the new **Direct2D GPU renderer on Windows** moves rasterization to the GPU with major wins for transforms and image fills ([JUCE 8 Direct2D overview](https://juce.com/blog/juce-8-feature-overview-direct-2d/), [perf update thread](https://forum.juce.com/t/direct2d-performance-update/65008)), matching CoreGraphics on macOS. One codebase, one language, no bridge, sample-accurate meter/visualizer updates via a lock-free FIFO and `VBlankAttachment`. This is how virtually every polished commercial JUCE plugin is built. Use the Melatonin Inspector (bundled in Pamplejuce) for layout debugging ([awesome-juce](https://github.com/sudara/awesome-juce)).

**(b) JUCE 8 WebView (`juce::WebBrowserComponent`) — credible, with real trade-offs.** JUCE 8 first-classed WebView UIs: the component wraps the **OS-native** webview (WKWebView on macOS, Edge/Chromium WebView2 on Windows), with relay/attachment classes binding web controls to `AudioProcessorValueTreeState` parameters ([JUCE 8 WebView feature overview](https://juce.com/blog/juce-8-feature-overview-webview-uis/), [class docs](https://docs.juce.com/master/classjuce_1_1WebBrowserComponent.html), [Jan Wilczek's tutorial repo](https://github.com/JanWilczek/juce-webview-tutorial)).
- *Pros:* React/Vue + component libraries; hot-reload iteration; frontend developers (and AI assistants, which are exceptionally strong at React/CSS) can build the UI without C++; WebGL for fancy visualizers; nothing bundled in the binary.
- *Cons:* **cross-platform rendering differences** between WebKit and Chromium (fonts, filters, scroll behavior — you now QA two browser engines); **Windows WebView2 user-data-folder issues in plugin contexts** (must redirect to a writable temp location or the webview fails) and reliance on the WebView2 runtime being present (pre-installed on Win 11, rolled out to most Win 10 mid-2022); no widgets out of the box; all parameter formatting/gesture logic must be mirrored across the JS/C++ bridge (`convertTo0To1` etc. must be hand-exposed); reported leak edge cases (e.g. [nativeAction memory leak thread](https://forum.juce.com/t/webview-nativeaction-memory-leak/64687)); higher memory footprint per instance; and low-latency audio-synced visualization (a grain cloud display) is harder across the JS bridge than in a native component. Community consensus in [WebView vs JUCE graphics](https://forum.juce.com/t/webview-vs-juce-graphics/61156) is roughly: great for form-heavy/marketing-grade UIs and fast iteration, still second choice for tightly audio-coupled custom widgets.

**(c) PNG/vector filmstrips.** The classic KnobMan workflow: pre-rendered frame strips per control. This is a legacy technique best suited to skeuomorphic 3D-rendered knobs; for a flat Baby Audio aesthetic it's strictly worse — large binaries, painful HiDPI/scaling (you need 1x/2x/tiled variants), no runtime theming or resize, no animated modulation rings. Only use pre-rendered assets for genuinely photographic elements; draw everything else as vectors.

**Recommendation:** (a) as the product UI, optionally using (b) during design exploration (an AI assistant can iterate a React mock in minutes, then you port the final design to `juce::Graphics`). If your priority flips hard toward AI-generated UI velocity and you accept the QA overhead, WebView is now mature enough to ship — several commercial plugins do — but for a granular synth whose hero element is a real-time grain visualizer, native drawing is the safer, tighter choice.

---

## 2. Granular DSP Architecture

### 2.1 Canonical architecture (Bencina model)

The reference design remains Ross Bencina's *Implementing Real-Time Granular Synthesis* (2001, published in Audio Anecdotes III): a **Scheduler** owns grain activation state and mixes active grains; a **SequenceStrategy** supplies inter-onset times and durations; **Grain** objects combine an envelope with a **Source** (tapped delay line for live input, stored sample for file-based, or synthetic). Bencina's key performance finding: unify scheduling, parameter generation and synthesis inside the granulator rather than using generic event schedulers — per-grain generic events are too much overhead ([paper](https://www.researchgate.net/publication/252353068_Implementing_Real-Time_Granular_Synthesis), [PDF mirror](https://docslib.org/doc/4055665/implementing-real-time-granular-synthesis-ross-bencina-draft-of-31st-august-2001)). Curtis Roads' *Microsound* (MIT Press, 2001) is the theory companion (grain durations 1–100 ms, density/duration/envelope taxonomy) — background reading, not code.

Concretely:

```
GranularEngine
├── GrainPool          — std::array<Grain, kMaxGrains>, preallocated, freelist of indices
├── Scheduler          — per-stream inter-onset accumulator (samples), spawns grains
│                        at sample-accurate offsets within each block
├── SourceBuffer       — live: ring buffer;  sample: immutable ref-counted buffer
├── WindowTable        — precomputed envelope tables (or per-grain polynomial eval)
└── Output mix         — per-grain equal-power pan → stereo accumulate
```

**Grain scheduling, sample-accurate.** Keep a per-stream phase accumulator in samples: `nextOnset -= blockSize`; while `nextOnset < blockSize`, activate a grain with `startOffsetInBlock = nextOnset`, then `nextOnset += interOnsetInterval` (periodic) or `+= -log(rand01()) * meanInterval` (Poisson/asynchronous — Bencina discusses both stochastic onset methods). Each grain renders from its intra-block offset, so onsets are sample-accurate regardless of block size, and automation of density/size is latched per grain onset.

**Polyphony and the grain pool.** Preallocate a fixed pool — **128 is a comfortable product spec; 256 is a safe ceiling** (Quanta-class instruments sit in this range; Emergence advertises up to 600 grains across 4 streams as its extreme — [KVR](https://www.kvraudio.com/product/emergence-by-daniel-gergely)). Never allocate on the audio thread: grains are POD-ish structs `{ srcPos (double), increment, samplesRemaining, envPhase/envInc, gainL, gainR, active }` recycled via a freelist or simple linear scan of an `active` flag. When the pool is exhausted, either drop new grains or steal the grain nearest completion (cheapest, least audible). Budget CPU as `grains ≈ density × duration`; expose a voice cap parameter.

**Live input vs. file buffer.**
- *Live granular (effect mode):* a preallocated **circular buffer** (e.g. 2–10 s at max sample rate) written every block; grains read at `writePos − delay − grainProgress`. Guard against grains overrunning the write head (max grain length + max pitch-up must fit in the frozen "safe" region behind it); a **Freeze** control simply stops writing — this is exactly the Clouds/Emergence model (Emergence: "continuously records the input into a buffer... played back as many short grains" — [KVR](https://www.kvraudio.com/product/emergence-by-daniel-gergely)).
- *Sample granular (instrument mode, Quanta/Portal-style):* load files on a background thread into an immutable buffer; publish to the audio thread via an atomic pointer swap of a **reference-counted** buffer object, with the old buffer released on the message thread (never `free()` on the audio thread). Drag-and-drop is just this pipeline plus `juce::FileDragAndDropTarget`.

**Window functions.** Ship **Hann** as default, **Tukey** (adjustable flat-top ratio — one knob morphs click-free from rectangular-ish to Hann) and **Gaussian** (smoothest spectrum) with a "shape/skew" macro. Implementation: either per-grain incremental evaluation (Bencina reviews three efficient envelope algorithms including trapezoidal and raised-cosine recursions) or a single 2048–4096-point table per shape with linear interpolation; a 2D morph (shape × skew) can be two table lookups and a crossfade. Recompute tables only on the message thread.

**Pitch via resampling — interpolation quality.** Per-grain playback increment = `2^(semitones/12)`. Quality ladder:
- *Linear:* audible HF rolloff/aliasing when transposing, but in a dense cloud (32+ overlapping grains) it's effectively masked. Fine as a "draft" or for very high densities.
- *Cubic Hermite / Catmull-Rom (4-point, 3rd order):* the sweet spot for granular — ~4 multiply-adds/sample, dramatically cleaner than linear. Use **Olli Niemitalo's "Polynomial Interpolators for High-Quality Resampling of Oversampled Audio"** ([deip.pdf](http://yehar.com/blog/wp-content/uploads/2009/08/deip.pdf)) as the canonical reference; its headline result is that *oversampled* polynomial interpolators (e.g. 2x-oversample the source once at load, then 4-point optimal interpolator) get you near-sinc quality for a fraction of the cost.
- *Windowed sinc (8–32 tap):* best quality, but at 256 simultaneous grains the cost multiplies; reserve for an offline "HQ render" mode or for low-density/long-grain settings. Recommended spec: **Hermite per grain, with the source buffer pre-upsampled 2x at load** (memory is cheap; per-grain CPU is not), per deip.pdf.

**Per-grain stereo.** At grain onset, draw pan from `basePan ± spread × rand`, convert to **equal-power gains** (`gL = cos(θ), gR = sin(θ)`), fix for the grain's lifetime. Add optional per-grain random level (±dB) and a stereo "source offset" (slightly different read positions L/R) for width. This per-grain randomization is what makes granular textures sound expensive and is nearly free.

**Real-time safety and UI communication.**
- Parameters: `AudioProcessorValueTreeState` atomics, read once per block, smoothed (`juce::SmoothedValue`) — but grain-level parameters (pitch, size, position) are **latched per grain at onset**, which both avoids zipper noise and is idiomatic granular behavior.
- Commands/events (load sample, freeze toggle, grain-spawn notifications for the visualizer): **lock-free SPSC FIFO** (`juce::AbstractFifo` or a ring of POD structs) in each direction. The grain visualizer reads spawn events from the audio→UI FIFO on a vblank timer.
- Absolutely no locks, allocations, file I/O, or logging in `processBlock`; enforce with tests (see §4).

**Relationship to time-stretching.** Granular *is* a time-domain stretching family: position scan rate ≠ 1 gives time-stretch with grain-overlap artifacts that are the aesthetic. **PSOLA** is pitch-synchronous granular (grains aligned to pitch periods) — excellent for monophonic voice, wrong tool for a texture instrument. **Phase vocoder** (STFT) stretching is polyphonic and smooth but smears transients. The pragmatic hybrid used by modern products: granular engine as the creative core, plus an optional "clean" stretch mode powered by **Signalsmith Stretch** — a polished, **MIT-licensed** C++ header-only pitch/time library you may legally embed in a commercial product ([repo](https://github.com/Signalsmith-Audio/signalsmith-stretch), [design writeup](https://signalsmith-audio.co.uk/writing/2023/stretch-design/)). Geraint Luff's Signalsmith blog/ADC talks are also the best modern articles on stretch/interpolation trade-offs.

### 2.2 Open-source references: what you can legally use

| Project | License | Legal status for a closed-source commercial plugin |
|---|---|---|
| **Mutable Instruments Clouds** (`clouds/` in [pichenettes/eurorack](https://github.com/pichenettes/eurorack)) | **MIT** (STM32F module code is MIT; only old AVR projects are GPL3; hardware cc-by-sa) — verified in the [repo README](https://github.com/pichenettes/eurorack) and [MI docs](https://pichenettes.github.io/mutable-instruments-documentation/modules/clouds/open_source/) | **Port/reference freely with attribution.** The single best real-world granular codebase to study: grain player, ring buffer, window handling, µ-law buffer compression. |
| **Mutable Instruments Beads** | **Closed** — never open-sourced ([MOD WIGGLER thread](https://www.modwiggler.com/forum/viewtopic.php?t=244774&start=1625)) | Cannot reference code; behavior/UX inspiration only. |
| **Argotlunar** (delay-line granulator) | **GPL v2** ([site](https://mourednik.github.io/argotlunar/)) | Read for ideas; **do not copy code** into a closed-source product. |
| **gRainbow** (StrangeLoopsAudio) | **GPL-3.0** ([repo](https://github.com/StrangeLoopsAudio/gRainbow)) | Same: study only (nice JUCE granular + pitch-detection reference). |
| **Emergence** (Daniel Gergely) | **Not open source** — distributed via itch.io/Plugin Boutique, no public repo found ([itch.io](https://daniel-gergely.itch.io/emergence), [danielgergely.net](https://danielgergely.net/emergence)) | Feature/UX benchmark only (4 streams, 600 grains, LFO/macro/randomization mod system). |
| **Signalsmith Stretch** | **MIT** ([repo](https://github.com/Signalsmith-Audio/signalsmith-stretch)) | Embeddable. |
| **Vital / Surge XT** (modulation architecture references) | GPL-3.0 | Study architecture, don't copy code. |
| **Bencina paper / Roads *Microsound* / Niemitalo deip.pdf** | Publications | Ideas/algorithms freely implementable. |

Rule of thumb: **MIT/ISC/zlib = usable; GPL = readable, not portable** (copying GPL code obligates releasing your source under GPL). Clean-room reimplementation from a GPL project's *observed behavior or described algorithm* is fine; copying expression is not.

---

## 3. Modulation System

### 3.1 How Quanta 2 actually does it

Quanta 2 does **not** use a spreadsheet-style mod matrix. Sources: **four FEGs** (flexible envelope generators — arbitrary function generators up to 99 steps with per-step curves, loop points, tempo sync), **two FLFOs** (bipolar LFOs with amplitude/phase/shape/skew/warp for a near-unlimited waveform palette, sync + retrigger), **four macro knobs** (with global MIDI CC learn), plus full **MPE** (per-note pressure/slide/bend). Assignment is per-destination: **right-click any knob → assign/remove any source**, with an **animated ring around the knob** visualizing the live modulation ([Synth and Software review](https://synthandsoftware.com/2023/08/audio-damage-quanta-2-the-synth-and-software-review/), [KVR product page](https://www.kvraudio.com/product/quanta-2-by-audio-damage), [SOS review of Quanta 1](https://www.soundonsound.com/reviews/audio-damage-quanta)). Drag-and-drop in Quanta refers to sample loading; competitors like Vital/Portal use drag-from-source-onto-knob — either gesture sits on the same underlying architecture. Copy this UX: it is dramatically friendlier than a matrix page, and the modulation ring is table stakes in 2026.

### 3.2 Recommended architecture

- **Routing data:** a flat, fixed-capacity array of routes `{ sourceId, destId, depth, curve, bipolar }` (e.g. max 64). Edits come from the UI through the lock-free FIFO; the audio thread swaps in the new table at block boundaries. No maps, no per-route heap objects.
- **Block-rate evaluation with per-sample smoothing** (the Surge/Vital pattern): evaluate every source once per control block (16–64 samples; Surge uses 32), then for each modulated destination compute `final = clamp(base + Σ depth_i × source_i)` and **ramp linearly across the block** (or one-pole smooth) so nothing zippers. This gives you hundreds of routes for negligible CPU ([KVR: implementing a mod matrix](https://www.kvraudio.com/forum/viewtopic.php?t=593782); Surge co-evaluates all sources per 32-sample step — [Surge docs](https://surge-synthesizer.github.io/rack_manual/)). Reserve true audio-rate modulation (Vital-style) only for destinations that audibly need it — usually none in a granular instrument, because:
- **The granular trick: per-grain latch.** Grain pitch, position, size, pan, and level are sampled from the modulation system **at each grain onset**. With dozens–hundreds of onsets per second this *sounds* like audio-rate modulation while costing block-rate money, and it's the idiomatically correct behavior for granular. This is your unfair advantage over generic synth architectures.
- **Sources:** 2–4 LFOs (shape/skew/warp morphing, tempo sync), 2–4 flexible envelopes or function generators, random/S&H (per-block noise latched at rate), 4 macros with MIDI learn, MPE dimensions (per-voice sources in instrument mode), velocity/keytrack. Keep per-voice vs. global source separation explicit in the type system.
- **Smoothing constants:** ~10–20 ms one-pole for macros/UI-driven values; envelopes/LFOs need only the block ramp; sample-position changes should be latched per grain (never smoothed continuously, which causes pitch artifacts).
- **UI:** right-click assign menu + drag-drop assignment, animated value rings (`Timer`/`VBlankAttachment` reading a per-parameter modulated-value atomic published by the audio thread).

Study (don't copy — GPL): Vital's `modulation` connection design and Surge XT's `ModulationSource` hierarchy.

---

## 4. Project Setup (JUCE 8 + CMake, 2026)

### 4.1 Repo structure — start from Pamplejuce

**[Pamplejuce](https://github.com/sudara/pamplejuce)** is the de-facto 2026 template and matches this project's needs almost exactly: JUCE 8 + CMake (≥3.25), **JUCE as a git submodule**, **CPM** for other dependencies, **Catch2 v3** test + benchmark targets, **pluginval** in CI, Melatonin Inspector, and GitHub Actions workflows that build/sign on macOS, Windows and Linux, including **macOS notarization and Windows signing via Azure Trusted Signing / Azure Key Vault** ([README](https://github.com/sudara/pamplejuce/blob/main/README.md)). Suggested layout:

```
/CMakeLists.txt            # juce_add_plugin(FORMATS VST3 AU AAX Standalone), C++20
/JUCE                      # submodule (pin a release tag)
/libs/…                    # CPM: clap-juce-extensions, signalsmith-stretch, melatonin_inspector
/source/
   engine/                 # framework-free granular DSP (no JUCE UI deps) — the testable core
   modulation/             # sources, routing table, smoothing
   plugin/                 # AudioProcessor, APVTS, editor, LookAndFeel
/tests/                    # Catch2: unit + offline-render regression
/.github/workflows/        # build matrix, pluginval, sign+notarize, release artifacts
/VERSION
```

**FetchContent vs. submodule for JUCE:** either works; prefer the **submodule (or CPM with a pinned tag)** — exact reproducible pinning, easy local patching, better CI cache behavior than re-fetching, and it's what Pamplejuce ships. Plain `FetchContent` is fine for small deps but re-downloading JUCE (~large) on cache misses hurts CI. (Background: [Pamplejuce CMakeLists](https://github.com/sudara/pamplejuce/blob/main/CMakeLists.txt); a good independent walkthrough is [Plugins for Everyone: cross-platform JUCE with CMake & GitHub Actions](https://reillyspitzfaden.com/posts/2025/08/plugins-for-everyone-crossplatform-juce-with-cmake-github-actions/).)

### 4.2 CI, signing, formats

- **Matrix builds:** macOS runner producing a **universal binary** (`CMAKE_OSX_ARCHITECTURES="arm64;x86_64"`), Windows (MSVC), optional Linux (VST3/CLAP + headless tests — cheapest runner, catches UB early).
- **Validation in CI:** run **[pluginval](https://github.com/Tracktion/pluginval)** at high strictness on every build, plus Catch2 tests; add an ASan/TSan job — data races between UI and audio thread are the classic plugin bug class.
- **Testing strategy:** keep the engine JUCE-UI-free so Catch2 can drive it headless. Unit tests: window symmetry/energy, scheduler determinism at varied block sizes (render same seed at 64/512/4096-sample blocks → identical output), interpolator SNR vs. reference sinc, grain-pool exhaustion behavior, denormal safety, and a "no allocation in processBlock" assertion (override global new in tests or use an allocation-counting allocator). Regression tests: **offline renders** of factory presets to buffers, compared by RMS/peak/spectral hash with tolerance — catches "the reverb tail changed" bugs AI-assisted refactors love to introduce.
- **macOS signing/notarization:** Apple Developer ID ($99/yr), `codesign` with hardened runtime → `notarytool` → staple, for both plugin bundles and the installer. Pamplejuce's workflow implements this.
- **Windows signing:** OV/EV cert or the newer **Azure Trusted Signing** route (cheap, CI-friendly; built into Pamplejuce). Round-up of the whole landscape: [Moonbase: Code signing audio plugins in 2025](https://moonbase.sh/articles/code-signing-audio-plugins-in-2025-a-round-up/).
- **AAX:** request a (free) developer account via **devauth@avid.com**, get the AAX SDK (NDA — keep AAX SDK out of the public repo), and sign with **PACE Eden** — mandatory for release Pro Tools, but **free for signing-only** (Avid enrolls registered developers in the normally-$500/yr PACE plan at no cost; you need an iLok for local signing or use PACE cloud signing) ([Avid AAX developer portal](https://developer.avid.com/aax/), [HISE: how I got my plugin codesigned for AAX](https://forum.hise.audio/topic/8190/how-i-got-my-plugin-codesigned-for-aax), [Venn Audio on PACE cloud signing in CI](https://www.vennaudio.com/how-we-incorporate-paces-cloud-signing-tools-into-our-build-pipeline-for-free-suite/)). Ship AAX in a later milestone; VST3+AU covers ~95% of the target market at launch.
- **CLAP:** not first-party in JUCE; add **[clap-juce-extensions](https://github.com/free-audio/clap-juce-extensions)** (MIT, maintained by the CLAP group). CLAP adoption in 2026: Bitwig, REAPER, FL Studio, and others (~15 DAWs) support it, but it complements rather than replaces VST3 ([Wikipedia](https://en.wikipedia.org/wiki/CLever_Audio_Plug-in), [u-he CLAP page](https://u-he.com/community/clap/), [ProducerGrid 2026 overview](https://producergrid.com/blog/clap-plugin-format-everything-you-need-to-know/)). Cheap to add, good goodwill signal.

---

## 5. Final Recommendation

**Build with JUCE 8 (C++20, CMake, JUCE pinned as submodule), UI via custom `juce::Graphics`/LookAndFeel vector drawing, repo structured like Pamplejuce.**

1. **Framework: JUCE 8 commercial track.** Start free on Starter/AGPL while prototyping; buy Indie when revenue requires it (verify current caps at [juce.com](https://juce.com/get-juce/) — community-reported Starter cap is ~$20k/yr, no splash screen in JUCE 8). Only JUCE + iPlug2 can ship AAX at all, and JUCE wins decisively on ecosystem, hiring, longevity, and AI-assistant fluency. nih-plug (no AU, maintenance mode), DPF (Linux-centric), Elementary (wrong DSP model for granular), and Cmajor (ecosystem risk) all fail at least one hard requirement.
2. **UI: native vector JUCE UI**, with JUCE 8's Direct2D backend giving modern GPU-backed rendering on Windows. Baby Audio-grade polish is a design problem, not a framework problem — flat 2D + subtle animation is exactly what `juce::Graphics` does well, and the grain-cloud visualizer wants a native lock-free audio→UI pipeline. Keep JUCE 8 WebView in your back pocket for AI-accelerated design prototyping (or pivot to it if UI iteration speed proves more valuable than single-codebase QA).
3. **DSP: Bencina-style engine** — preallocated 256-grain pool, sample-accurate inter-onset scheduler, ring buffer (live mode) + ref-counted immutable sample buffer (instrument mode), Hann/Tukey/Gaussian morphable windows, Hermite interpolation over a 2x pre-upsampled source (per Niemitalo), per-grain equal-power pan/spread, all UI communication over lock-free FIFOs. **Port from Clouds (MIT) freely; study Argotlunar/gRainbow/Vital/Surge (GPL) without copying; embed Signalsmith Stretch (MIT) for a clean-stretch mode.**
4. **Modulation: Quanta-style right-click/drag assignment onto any knob** with animated mod rings; flat route table, block-rate source evaluation with per-block ramping, and **per-grain parameter latching** as the signature granular behavior; sources = 2 morphing LFOs, 2–4 flexible envelopes, S&H/random, 4 MIDI-learnable macros, MPE.
5. **Ship VST3 + AU first** (signed + notarized via Pamplejuce's GitHub Actions), **CLAP via clap-juce-extensions** at launch, **AAX in milestone 2** after Avid/PACE enrollment; pluginval + Catch2 unit tests + offline render regression tests gate every merge.

**Main trade-offs accepted:** C++ over Rust (memory safety discipline required, mitigated by sanitizer CI and the framework-free tested engine core); JUCE license cost at scale (immaterial relative to revenue at the tiers where it applies); native UI iteration is slower than React (mitigated by WebView prototyping and Melatonin Inspector); AAX adds PACE/iLok process overhead (deferred, well-documented path).
