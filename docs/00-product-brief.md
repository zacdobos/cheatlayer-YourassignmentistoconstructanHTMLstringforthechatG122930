# Product Brief — Granular Synthesis Plugin
### Synthesis of the research in `docs/research/` into concrete product decisions
*July 2026 — working draft, everything here is open for discussion*

---

## 1. The one-line concept

> **A live-input granular instrument with a touchable grain cloud: an effect that becomes a playable synth the moment you freeze it — wrapped in a friendly, flat, Baby Audio-style one-screen UI.**

## 2. The market moment (from the competitor research)

Two headline facts shape everything:

1. **Baby Audio shipped Grainferno (March 2026, $79 intro).** The "approachable-but-deep granular synth in a Baby Audio UI" slot is now literally occupied by Baby Audio. Cloning that look with the same feature set would launch us into a head-to-head loss.
2. **The clearest structural gap in the whole category is the effect/instrument bridge.** Effects granulate live input (Portal, Emergence, Fragments); synths granulate loaded files (Quanta, Novum, Grainferno). The only products that let you capture live audio and *play* it as a grain instrument are Ableton-locked (Granulator III, free but Suite-only) or €289 (Crusher-X). Nobody sells that cross-DAW at $99.

So: adopt the Baby Audio *design ethos* (flat vector, one screen, big macros, playful naming, hero visualizer, instant gratification) but stake the product on gaps Grainferno doesn't touch.

## 3. The three pillars (v1 differentiators)

Chosen from the ranked list in the competitor report — the three ideas that are simultaneously (a) unoccupied, (b) demoable in 30 seconds, and (c) buildable by a small team:

### Pillar 1 — Live Freeze: effect ⇄ instrument in one plugin
A rolling circular buffer always records the host input (effect mode). One click — **FREEZE** — captures the buffer, and the plugin becomes a polyphonic MIDI/MPE grain instrument playing that capture. Load samples by drag-and-drop too (instrument mode from file). One binary, both identities. *Beats: Portal (no playability), Quanta/Grainferno (no live input), Granulator III (Ableton-only), Crusher-X (price/UI).*

### Pillar 2 — Smart grains: onset/content-aware grain seeding
On capture or file load, run onset + pitch analysis in the background. A single **"MAGNET"** knob morphs grain placement from free scatter → gravitating to detected transients/pitched regions → hard onset-locked. Makes granular instantly musical on drums, vocals, and full loops — not just pads. *Nobody does this: Fragments only snaps capture timing; Graindad only triggers from transients.*

### Pillar 3 — The grain cloud is the interface
A hero visualizer where every particle is a real grain (true sample position, pitch = height, size = length, envelope = opacity). Grains are not just displayed — you interact there: click to set the playhead, drag an XY "swarm handle" (Portal's macro pad fused into the cloud), paint density. Spiritual successor to The Mangle's mourned emitter paradigm. *Grainferno shows grain activity on a waveform; it is not touchable.*

**Supporting features (table stakes done well):** drag-and-drop modulation with modulation rings (Quanta/Grainferno pattern) including generous random/chaos/probability sources (Portal's known gap); 4 relabelable macro knobs + dice randomizer; MPE + CLAP from day one; 2 morphable sample layers (answer to Quanta's single-slot complaint); efficiency as a headline spec (SIMD, per-grain latch modulation — target "hundreds of grains at single-digit CPU"); scale-locked grain pitch (Portal's most-loved musical feature); real preset browser with tags + preset morphing later.

**Explicitly out of v1:** AAX (milestone 2), surround/Ambisonics (GrainDust/XStream own it at $224–299; consider binaural-lite later), iPad/Linux, heavy "AI" branding.

## 4. Look and feel (from the design research)

- **Ethos:** flat 2D vector, fully resizable, one screen, no menu-diving, progressive disclosure via **PLAY / DESIGN / FX** views (Grainferno-validated), playful control names (working set: SWARM, DRIFT, MELT, SHIMMER, MAGNET, FREEZE), animate-with-signal/rest-without-it.
- **Palette:** lead candidate is **Option A "Frost/Bloom"** from the design doc — cool off-white/near-black-blue fields with coral + cornflower accents — deliberately the *opposite temperature* of Grainferno's inferno theme. Ship light + dark from day one.
- **Type:** Inter (UI) + Space Grotesk (display), JetBrains Mono (values) — all SIL OFL.
- **Layout:** hero grain cloud (~55% height) with waveform strip and in-cloud XY handle; 4 macro knobs below; tooltip strip + mix/meter/limiter footer. Full spec in `docs/research/03-design-language.md` §4.

## 5. How we build it (from the technical research)

- **JUCE 8, C++20, CMake**, repo modeled on Pamplejuce; JUCE pinned as submodule. Free Starter tier while building; buy Indie only when revenue requires.
- **UI:** custom `juce::Graphics` + LookAndFeel vector drawing (Direct2D on Windows). WebView/React only as a throwaway design-prototyping tool.
- **Engine:** framework-free C++ granular core (Bencina architecture) — preallocated 256-grain pool, sample-accurate scheduler, ring buffer (live) + ref-counted immutable buffer (file), Hann/Tukey/Gaussian morphable windows, Hermite interpolation over 2x pre-upsampled source, per-grain equal-power pan/spread, lock-free FIFOs to the UI. Port from Mutable Clouds (MIT) freely; study GPL projects without copying; embed Signalsmith Stretch (MIT) for a clean-stretch mode.
- **Modulation:** flat route table, block-rate sources with per-block ramping, **per-grain parameter latching** (sounds audio-rate, costs block-rate); sources = 2 morphing LFOs, 2–4 flexible envelopes, S&H/random/chaos, 4 macros, MPE.
- **Quality gates:** Catch2 unit tests on the headless engine, offline-render regression tests, pluginval + ASan/TSan in GitHub Actions (macOS universal + Windows), signing/notarization pipelines from day one.
- **Formats:** VST3 + AU + CLAP (clap-juce-extensions) at launch; AAX milestone 2 (Avid/PACE enrollment).

## 6. Pricing & positioning

- **$79 intro / $129 list** (the Grainferno/XStream playbook; expect ~$99 street via routine sales).
- Frictionless full-feature time-limited demo, **no iLok, no subscription** (Audio Damage's no-DRM goodwill; Portal's demo pain is a cited complaint).
- Public roadmap + visible update cadence — the category has a trust deficit (The Mangle abandoned, Portal never got 2.0). Being demonstrably alive is a feature.

## 7. Name

Working title needed. Candidates that fit the Baby Audio naming energy and the swarm/cloud identity (availability unchecked — trademark/KVR search required):
**Murmur** (murmuration — a swarm that moves like one organism; grain cloud in one word), **Swarm**, **Pollen**, **Nectar** (taken — iZotope), **Confetti**, **Stardust** (near GrainDust — avoid), **Flock**.
Current placeholder in code/docs: **Murmur**.

## 8. Milestones

| # | Milestone | Contents | Exit criterion |
|---|---|---|---|
| 0 | Repo & CI skeleton | Pamplejuce-style scaffold, empty plugin builds VST3/AU/CLAP + standalone, CI green, pluginval passes | Loads in a DAW, passes pluginval strictness 8 |
| 1 | Engine core | Grain pool, scheduler, windows, Hermite pitch, file buffer path, Catch2 suite | Deterministic renders across block sizes; unit tests green |
| 2 | Playable instrument | MIDI/MPE voices, APVTS parameters, minimal dev UI, sample drag-and-drop | Playable in Live/Logic/Reaper/Bitwig |
| 3 | Live mode + Freeze | Ring buffer, effect mode, FREEZE capture → instrument | The Pillar-1 demo works end-to-end |
| 4 | Modulation system | Route table, LFOs/envelopes/random/macros, drag-and-drop assign + rings | Any source → any knob, per-grain latch audible |
| 5 | Real UI | Grain-cloud visualizer, XY handle, PLAY/DESIGN/FX views, light/dark themes | Design-doc layout implemented, 60fps |
| 6 | Smart grains | Onset/pitch analysis worker, MAGNET behavior | Pillar-2 demo works on drums + vocals |
| 7 | Ship-ready | FX section, preset browser + factory presets, signing/notarization, manual | Beta build to testers |

## 9. Open questions for the user

1. Name / branding direction (see §7).
2. Commercial intent — sold product vs. free/portfolio? (Affects JUCE tier planning, DRM, AAX timing.)
3. Palette pick: Frost/Bloom (A), pastel trio (B), or Lab violet (C) — see design doc §4.1.
4. v1 scope check: are the three pillars the right bet, or should any of the deprioritized ideas (generative sequencing, spectral seasoning, binaural-lite) be promoted?
