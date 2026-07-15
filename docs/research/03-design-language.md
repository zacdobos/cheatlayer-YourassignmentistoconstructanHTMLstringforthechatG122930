# Baby Audio Design Language Research
### Reference doc for a new granular synthesis plugin UI
*Research date: July 2026. Note: babyaud.io and several publications block automated fetching, so product-page details are reconstructed from press reviews, the official Grainferno manual (PDF, fetched directly), and search-indexed excerpts. Inferred/low-confidence items are flagged.*

---

## 0. Important strategic finding first

**Baby Audio already ships a granular synth: Grainferno (released March 2026, $79).** It is described by Baby Audio as their "most advanced synthesizer to date" ([MusicRadar](https://www.musicradar.com/music-tech/baby-audios-most-advanced-synthesizer-to-date-is-a-granular-plugin-with-audio-rate-modulation-capable-of-creating-entirely-new-textures), [Synth Anatomy](https://synthanatomy.com/2026/03/baby-audio-grainferno-a-high-speed-morphable-granular-synthesizer-plugin.html), [product page](https://babyaud.io/grainferno)). Any new granular plugin "in the Baby Audio style" will be directly compared to it, so it is both the best style reference and the competitor to differentiate from. Full breakdown in section 1.11.

---

## 1. Product-by-product visual catalog

The current 14-plugin Complete Bundle (2026): Atoms, BA-1, Comeback Kid, Crystalline, Grainferno, Humanoid, IHNY-2, Parallel Aggressor, Smooth Operator Pro, Spaced Out, Super VHS, TAIP, Tekno, Transit 2 ([babyaud.io/complete-bundle](https://babyaud.io/complete-bundle), [babyaud.io/all-products](https://babyaud.io/all-products)). Free plugins: Magic Switch, Magic Dice, Warp, Baby Comeback, Pitch Drift ([babyaud.io/freebies](https://babyaud.io/freebies)). **"Crush" does not exist as a Baby Audio product** — likely a confusion with another vendor.

### 1.1 Crystalline (algorithmic reverb, 2022)
- **Palette:** Light and dark color modes toggled by a "Color" button; clean near-monochrome panels with a single accent. Sound On Sound calls it "future-retro styling… a passing resemblance to Teenage Engineering's OP-1," Tape Op says the clean GUI recalls "the interior of the spaceship Nostromo from Alien" ([SOS](https://www.soundonsound.com/reviews/baby-audio-crystalline), [Tape Op](https://tapeop.com/reviews/gear/150/crystalline-reverb-plug-in)).
- **Layout:** One screen, six labeled zones (Reflections, Depth, Clean-Up, Shape, Output, Start/End). "No menu-diving other than presets" ([BPB](https://bedroomproducersblog.com/2022/04/05/crystalline-review/)).
- **Controls:** Notably almost **no conventional knobs** — "instead of dials, faders, or numbers… you are greeted with various geometric vector graphics" (stepped selectors, segment strips) ([Producer Hive](https://producerhive.com/buyer-guides/vst/baby-audio-crystalline-review/)).
- **Visualizer:** Animated 3D "waterfall" decay display as the centerpiece graphic ([SOS](https://www.soundonsound.com/reviews/baby-audio-crystalline)).
- **Fully resizable vector UI.** Reviewers repeatedly praise it as "a total reimagining of the traditionally convoluted reverb layout" ([Mixdown](https://mixdownmag.com.au/reviews/review-baby-audio-crystalline-algorithmic-reverb/)).

### 1.2 Spaced Out (reverb/delay/modulation, 2021)
- **Palette:** Light and dark modes; deep space-themed backdrop with glowing accents. MusicRadar: "a cross between NI Massive X and HAL, the naughty computer from 2001" ([MusicRadar](https://www.musicradar.com/reviews/baby-audio-spaced-out), [BPB](https://bedroomproducersblog.com/2021/02/13/baby-audio-spaced-out-review/)).
- **Layout:** Three zones — Echoes (left, 16-step wet-signal sequencer grid), Space engine (right, a **large circular XY controller** where quadrants select modulation type/intensity/reverb time), and a central **XY joystick mixer** blending Echoes vs Space ([SOS](https://www.soundonsound.com/reviews/baby-audio-spaced-out), [FutureMusic](https://futuremusic.com/2021/02/baby-audio-spaced-out-plug-in-review/)).
- **Flat 2D:** "Simple, clean, and not trying to look like vintage gear" ([Tape Op](https://tapeop.com/reviews/gear/142/spaced-out-effects-plug-in)).
- Also introduced the **generative dice** (randomizer) concept that recurs across the line.

### 1.3 Parallel Aggressor (parallel compression + saturation, 2020)
- **Palette:** Three shading schemes; neutral panels that **develop an orange hue as you push the Spank/Heat amounts** — color as metering ([MusicTech](https://musictech.com/reviews/plug-ins/baby-audio-parallel-aggressor/), [SOS](https://www.soundonsound.com/reviews/baby-audio-parallel-aggressor)).
- **Layout:** Perfect bilateral symmetry: Spank (compression) left, Heat (saturation) right, each with **one very large 0–100 knob** plus an expanding gauge visual; three level faders (Dry/Spank/Heat) act as the mixer.
- **Naming:** "Spank" and "Heat" — flagship example of the playful macro-name convention.

### 1.4 TAIP (AI tape saturation, 2021)
- **Palette:** Three color schemes — black, white, grey ([Audio Plugin Guy](https://www.audiopluginguy.com/review-baby-audio-taip/)).
- **Layout/graphic:** "A tape cassette reimagined for the future" — two abstract **tape reels that light up and rotate with signal**; left reel = Drive, right reel = Output. Eight small controls in a bottom row (Noise, Wear, Glue, Input, Model, Presence, Hi-Shape, Lo-Shape) ([Headliner](https://headlinerhub.com/baby-audio-taip-review-does-this-ai-powered-tape-emulation-plugin-deliver.html), [MusicTech](https://musictech.com/reviews/plug-ins/baby-audio-taip-review/)).
- Single screen, resizable; "modern, minimalist styling… distinctive reel-to-reel graphics animated during playback" ([MusicRadar](https://www.musicradar.com/reviews/baby-audio-taip)). This is Baby Audio's signature move: skeuomorphic *concept*, flat vector *execution*.

### 1.5 Smooth Operator / Smooth Operator Pro (spectral resonance suppressor, 2021 / 2025)
- **Palette:** Three pastel schemes — "baby pink, baby blue and mint" for the FFT spectrogram ([MusicRadar](https://www.musicradar.com/reviews/baby-audio-smooth-operator), [SOS](https://www.soundonsound.com/reviews/baby-audio-smooth-operator)).
- **Layout:** The **display is the interface** — a draggable 5-node threshold curve overlaid on a live animated spectrogram; small controls dotted around the edge. Gain reduction is drawn spectrally descending from above the signal ([Mixonline](https://www.mixonline.com/technology/reviews/baby-audio-smooth-operator-a-real-world-review), [Magnetic](https://magneticmag.com/2025/06/baby-audio-smooth-operator-pro-review-this-next-level-spectral-processor-gets-an-editors-choice-award/)).
- Demonstrates the "curve + live visual = whole UI" pattern.

### 1.6 Transit / Transit 2 (transition multi-FX with Andrew Huang, 2023 / 2024)
- **Palette:** Clean light modular panel; **Transit 2 added a dark mode** ([Magnetic](https://magneticmag.com/2024/11/transit-2-review-baby-audios-collab-with-andrew-huang-is-undoubtedly-an-upgrade/)).
- **Layout:** Slot-based modular FX rack in one window; the hero control is the giant **"T" macro knob** — every parameter can be given its own range, direction and slope around the macro, with range markers drawn on the knob's ring ([MusicTech](https://musictech.com/reviews/plug-ins/baby-audio-transit-2-review-andrew-huang/), [The Plugin Report](https://thepluginreport.com/2025/10/17/baby-audio-transit-2-smarter-transitions-less-pain/)).
- Key precedent for "one macro knob drives everything" and for drawing modulation ranges directly on knob rings.

### 1.7 BA-1 (Yamaha CS01 "evolution" synth, 2023)
- **Palette:** Four period-appropriate UI colorways — grey, blue, purple, orange — pitched as retro aesthetics *and* a way to distinguish instances ([BPB](https://bedroomproducersblog.com/2023/04/24/baby-audio-ba1/), [MusicTech](https://musictech.com/reviews/baby-audio-ba-1-cs01-synth/)).
- **Layout:** Slider-heavy, signal-flow-ordered panel like the hardware, plus a "back panel" for extras; flat vector, resizable ([SOS](https://www.soundonsound.com/reviews/baby-audio-ba-1)).
- Most skeuomorphic-leaning product, but still flat 2D "evolution not emulation" ([MusicRadar interview](https://www.musicradar.com/news/baby-audio-interview)).

### 1.8 Atoms (mass-spring physical modeling synth, 2023)
- **Layout:** The clearest template for a granular hero-visualizer plugin: **six main knobs (Chaos, Order, Force, Drive, Overtones, Filter) huddled around a large central atom-style visualizer** that draws the mass-spring network live — "colored electrons whizz around… lights up with pleasing dots and lines"; "mostly eye candy, albeit very pretty eye candy" ([MusicRadar](https://www.musicradar.com/reviews/baby-audio-atoms-review), [Audio Plugin Guy](https://www.audiopluginguy.com/review-atoms-from-baby-audio/), [CDM](https://cdm.link/baby-audio-atoms-tested/)).
- **Palette:** Soft pale neutral field with fine line-art particles and small accent dots (inference from screenshots; reviews only say "attractive and clean").
- Made physical modeling — a "difficult" synthesis type — feel approachable, which is exactly the brief for granular.

### 1.9 Humanoid (vocal transformer/hard-tuner, 2024)
- **Palette/finish:** Light and dark themes; a "tactile-plastic look" — flat but with subtle material cues ([CDM](https://cdm.link/baby-audio-humanoid-review/)).
- **Layout:** Single resizable window, five logical panels (Pitch, Synthesize, Filter, Utility, Effects); gear icons progressively disclose advanced parameters ([SOS](https://www.soundonsound.com/reviews/baby-audio-humanoid), [MusicTech](https://musictech.com/reviews/plug-ins/baby-audio-humanoid-review/)).
- **Naming:** "Robotify," "Warble," "Smoothing" — descriptive-playful control names ([MusicRadar](https://www.musicradar.com/music-tech/plugins/baby-audios-take-on-vocal-processing-is-a-stunning-simple-and-effective-one-baby-audio-humanoid-review)).

### 1.10 Tekno (drum synthesizer, 2025)
- **Palette:** "Greys and pastel colours reminiscent of boutique synthesizers," minimal and colorful ([Mixdown](https://mixdownmag.com.au/reviews/review-baby-audio-tekno-drum-synthesizer/), [DATABROTH](https://www.databroth.com/blog/tekno-review)).
- **Layout:** One-window, dynamically adaptive UI; a matrix of **18 hexagons** as playable voice selectors — a strong example of a single bold geometric motif carrying the whole identity ([MusicTech](https://musictech.com/reviews/plug-ins/baby-audio-tekno-review/), [FutureMusic](https://futuremusic.com/2025/12/baby-audio-tekno-review/)).

### 1.11 Grainferno (granular synth, 2026) — the key reference
From the [official manual](https://babyaudiosoftware.s3.us-east-2.amazonaws.com/Grainferno+Baby+Audio+Manual.pdf) and reviews:
- **Two view modes:** **Play mode** (sample selection + playhead + four Macro knobs only) vs **Design mode** (full grain engine, scaling options, modulation routing). Macros get **custom user labels per preset**.
- **Hero graphic:** full-width **sample waveform display** present in both views; click anywhere to set the grain-generation playhead; second sample shown below in a contrasting color; grain activity visualized in real time — "turn a knob and you see exactly how it affects the grain visualization" ([Sean Kim review](https://blog.imseankim.com/baby-audio-grainferno-review-granular-synth-dual-sample-morphing-2026/)).
- **Core knobs:** four primary controls (Size, Rate, Scan, Shape-type params) define most behavior ([MusicTech](https://musictech.com/reviews/plug-ins/baby-audio-grainferno-review/), [Attack](https://www.attackmagazine.com/reviews/gear-software/baby-audio-grainferno-granular-under-control/)).
- **Modulation:** drag-and-drop from 3 envelopes / 3 LFOs / etc. onto any knob; modulation range drawn **in grey on the parameter ring**; hover reveals an assignment pane (depth, polarity, bypass, delete).
- **Templates** as starting points: Grain, Tonal, Stretch, Slice, Chaos, Rhythmic.
- **Settings:** light/dark themes, resizable window, tooltips in the bottom panel, global limiter, OpenGL toggle, "save as default."
- 325 presets + 378-file factory sample library; separate FX view (incl. OTT, clipping) ([Sounds of Revolution](https://www.sounds-of-revolution.com/review-baby-audio-grainferno/)).

### 1.12 Earlier/smaller products
- **I Heart NY / IHNY-2** (2019/2022): the debut; pink-accented one-big-knob parallel compressor, evolved into IHNY-2 ([babyaud.io/ihny-2](https://babyaud.io/ihny-2), [SOS](https://www.soundonsound.com/reviews/baby-audio-heart-ny)).
- **Super VHS** (2019): six one-knob effects with playful names — Static, Heat, Shape, Magic, Drift, Wash — 80s palette; each knob secretly drives multiple parameters ([babyaud.io](https://babyaud.io/super-vhs-multi-fx-plugin), [Plugin Boutique](https://www.pluginboutique.com/product/2-Effects/53-Multi-Effect-/5900-Super-VHS)).
- **Comeback Kid** (2020): "retro look and streamlined layout; no submenus" ([MusicRadar](https://www.musicradar.com/reviews/baby-audio-comeback-kid)).

---

## 2. Distilled design principles (the "Baby Audio look")

1. **Flat 2D vector, resizable, screen-native.** No photoreal wood/metal. Bock explicitly rejects hardware "pictures": they "think about the screen as the native working environment for software tools" ([Attack Magazine interview](https://www.attackmagazine.com/features/interview/a-smooth-operator-caspar-bock-founder-of-baby-audio/)). Confirmed resizable across Crystalline, TAIP, Humanoid, BA-1, Grainferno.
2. **Conceptual (not literal) skeuomorphism.** TAIP's abstract reels, Atoms' atom, Tekno's hexagons: one metaphor, executed in flat geometry, animated by the audio.
3. **Selectable colorways instead of one fixed palette.** Almost every plugin ships 2–4 schemes (light/dark, or black/white/grey, or pastel trios, or BA-1's four retro colorways). Palettes are restrained duo/tri-tone: large neutral field + one or two accents. Pastels ("baby pink, baby blue, mint") are an on-brand pun.
4. **One screen, no menu-diving** — with a newer refinement: **progressive disclosure** (Humanoid's gear icons; Grainferno's Play vs Design modes) so beginners see macros and experts get depth.
5. **Big macro knobs with high-contrast indicators and on-ring modulation display.** Parallel Aggressor's giant 0–100 dials; Transit's "T" knob with range markers; Grainferno's grey modulation arcs on parameter rings.
6. **A central animated visualizer that reacts to sound** — Crystalline's waterfall, Atoms' atom, Smooth Operator's spectrogram, TAIP's reels, Grainferno's waveform/grain display. It's both feedback and brand.
7. **Playful, human control naming.** Spank, Heat, Magic, Static, Wash, Robotify, Warble, Chaos, Order.
8. **Instant gratification, macro-oriented.** One-knob effects that secretly drive many parameters (Super VHS); dice/randomizers (Magic Dice, Spaced Out); templates and huge preset counts (Grainferno's 325). MusicTech literally titled its Tekno review "instantly gratifying" ([MusicTech](https://musictech.com/reviews/plug-ins/baby-audio-tekno-review/)).
9. **Color as metering.** Parallel Aggressor panels blush orange under drive — state changes are communicated through hue and motion, not numeric readouts.
10. **Typography:** clean geometric/grotesque sans, generous letter-spacing, ALL-CAPS micro-labels under controls, minimal text overall. (Inferred from product imagery; no published brand-font documentation was found.)

---

## 3. Founders and how they build

- **Founder: Caspar Bock** — Danish, founder/owner/CEO; verified across [Attack Magazine](https://www.attackmagazine.com/features/interview/a-smooth-operator-caspar-bock-founder-of-baby-audio/), [ADAM Audio blog](https://www.adam-audio.com/blog/interview-with-caspar-bock-baby-audio/), [Crunchbase](https://www.crunchbase.com/person/caspar-bock), [LinkedIn](https://www.linkedin.com/in/casparbock/). **"Anders Kirk Johansen" could not be verified as a co-founder** — no source associates that name with Baby Audio; public materials credit only Bock, with the company described as NYC-based, founded 2019, built by "a European team" ([babyaud.io/about](https://babyaud.io/about)).
- **Background = advertising/product design, not DSP.** Bock worked "on the interactive side" of advertising in New York, "developing digital products for brands," and founded Baby Audio because he found existing software too complicated — "pure, fast and simple plugins was the foundation for the company" ([Attack](https://www.attackmagazine.com/features/interview/a-smooth-operator-caspar-bock-founder-of-baby-audio/), [Music Production Podcast #213](https://musicproductionpodcast.libsyn.com/213-caspar-bock-founder-of-baby-audio), [Brian Funk summary](https://brianfunk.com/blog/caspar-bock-baby-audio)). This design-first founder DNA explains the whole aesthetic.
- **Design philosophy quotes** (from the [MusicRadar BA-1 interview](https://www.musicradar.com/news/baby-audio-interview)):
  - On simplicity: he invokes Mark Twain's "sorry I wrote such a long letter, I didn't have time to make it shorter" — "the simpler we need something to be, the more time we end up spending on it."
  - UI design runs "almost as long as the codebase" — design is not a skin applied at the end.
  - "Evolutions, not emulations" of hardware.
  - Goal: "help producers take something generic and turn it into their own thing."
- **JUCE:** **Not publicly confirmed.** No interview, job posting, or credit found stating Baby Audio's framework. The OpenGL-rendering toggle in Grainferno's settings is consistent with a JUCE-style C++ codebase (common pattern), and they ship VST/VST3/AU/AAX + iOS (Atoms, BA-1 on the App Store), which JUCE facilitates — but treat this as plausible inference, not fact.
- Additional interviews: [Solidtrax "10 questions"](https://solidtrax.nl/interview/10-questions-for-caspar-bock/), [Music Production Podcast #213](https://musicproductionpodcast.libsyn.com/213-caspar-bock-founder-of-baby-audio) (audio), [ADAM Audio blog interview](https://www.adam-audio.com/blog/interview-with-caspar-bock-baby-audio/).

---

## 4. Design spec proposals for the granular plugin

*(Palettes below are original proposals in the Baby Audio spirit — not extracted brand colors.)*

### 4.1 Color palette directions (pick one dominant field + 1–2 accents; ship light/dark like Grainferno)

**Option A — "Frost / Bloom" (differentiates from Grainferno's inferno theme)**
| Role | Light theme | Dark theme |
|---|---|---|
| Background field | `#EEF1F4` cool off-white | `#14171C` near-black blue |
| Panel/well | `#FFFFFF` | `#1E232B` |
| Ink (text/knob bodies) | `#1B1F26` | `#E8ECF1` |
| Primary accent (grains, playhead) | `#FF5C49` coral | `#FF6A57` |
| Secondary accent (modulation) | `#3D7BFF` cornflower | `#5C8DFF` |

**Option B — "Baby pastel trio"** (leans into their pastel-scheme habit; offer as three switchable schemes): mint `#9FE7CE`, baby blue `#A9C8FF`, baby pink `#FFB6C9`, each paired with charcoal ink `#22262B` on warm paper `#F4F2EE`.

**Option C — "Lab violet" (dark-first, sound-design mood):** background `#171321`, panel `#221C31`, ink `#F0EDF7`, hero accent electric lilac `#B48CFF`, hot accent `#FFD166` for modulated values. Closest in mood to Spaced Out/Grainferno; use if targeting cinematic users.

Rules regardless of option: one dominant hue per theme, max two accents; accent reserved for *live* things (grains, playhead, modulation arcs); grey for structure; color intensity may increase with signal level (Parallel Aggressor trick).

### 4.2 Typography (open-license geometric sans, Futura/Circular energy)
- **Primary UI: Inter** (SIL OFL) — safest for small labels/values, huge weight range.
- **Display/logo + big knob labels: Space Grotesk** or **Manrope** (both OFL) — more character, geometric like Circular; **Poppins** (OFL) if you want true Futura-style geometry.
- **Numeric readouts: JetBrains Mono** or **Space Mono** (OFL) for tabular value displays.
- Conventions: control labels in 10–11px ALL CAPS, +6–8% letter-spacing, medium weight; values appear on hover/drag only; almost no other text on the panel.

### 4.3 Knob spec
- Flat filled circle (ink color), diameter ~64–80px for the 4 macro knobs, 40–48px for secondary dials at 1x scale.
- Indicator: single high-contrast stroke (3–4px, accent or background color) from center to rim — no bevels, no shadows deeper than 1–2% opacity.
- **270° arc track** around the knob in 12% grey; value arc fills in ink; **modulation range drawn as a translucent accent arc on the same ring** (Grainferno/Transit pattern), animated dot showing live modulated value.
- Drag-and-drop modulation targets; hover reveals an assignment chip (depth slider, polarity, bypass, trash) exactly as Grainferno does.
- Double-click reset, fine-drag with modifier, value tooltip in a fixed bottom strip (not floating) — Grainferno puts tooltips "in the center of the bottom panel."

### 4.4 Layout concept (one screen, ~980×640 base, freely resizable, OpenGL-accelerated)
```
+----------------------------------------------------------------------+
|  logo   presets < >   [PLAY | DESIGN | FX]   dice   A/B   gear       |
+----------------------------------------------------------------------+
|                                                                      |
|                 GRAIN-CLOUD VISUALIZER  (hero, ~55% height)          |
|      waveform strip along bottom edge; playhead click-to-set;        |
|      grains fly as accent-colored particles above the waveform       |
|                                                                      |
|   [XY pad, left third: X=position/scan, Y=size/density  (optional)]  |
+----------------------------------------------------------------------+
|   (o) SIZE      (o) DENSITY      (o) MOTION      (o) COLOR           |
|   4 macro knobs, user-relabelable, playful default names             |
+----------------------------------------------------------------------+
|  tooltip strip  |  mix  |  output meter  |  limiter                  |
+----------------------------------------------------------------------+
```
- **Play/Design duality** (validated by Grainferno and Humanoid): Play = visualizer + 4 macros + preset browsing; Design = engine params arranged around the same visualizer, modulation panel (3 env / 3 LFO) docked left.
- **Templates on the new-instance screen** (Grain, Tonal, Stretch, Chaos-style starting points) for instant gratification.
- Playful macro names: e.g. SWARM (density/scatter), DRIFT (scan/motion), SHIMMER (pitch spread/reverb), MELT (size/smear).

### 4.5 Grain visualization as the hero
Following the Atoms doctrine ("mostly eye candy — very pretty eye candy" that still tells you the model state):
- Each sounding grain = one particle spawned at its true sample position on the waveform axis; vertical position = pitch offset; size = grain length; opacity decays with the grain envelope; stereo pan = slight horizontal skew or color temperature.
- Density reads as swarm thickness; Scatter reads as horizontal spread; Reverse grains fly the opposite direction. The visual must be *derived from the actual engine state*, not decorative — that is the Baby Audio/Smooth Operator standard ("the display is the interface").
- Idle state: particles settle onto the waveform, keeping the panel calm — Baby Audio UIs animate with signal, and rest without it (TAIP reels stop when audio stops).

---

## 5. Patterns worth borrowing from Output Portal

Portal (Output's granular FX) is the category's UI benchmark ([Pro Audio Files](https://theproaudiofiles.com/portal-granular-fx-plugin-by-output/), [MusicRadar](https://www.musicradar.com/reviews/output-portal), [Magnetic](https://magneticmag.com/2024/01/portal-review/)):

1. **Central circular XY "portal" that is simultaneously a control and a visualizer** — dragging it adjusts two assignable macros at once, and its animated appearance changes with granulator settings in real time. Borrow: make the XY pad live *inside or beside* the grain cloud so performing and watching are one gesture.
2. **Drag-a-plus-symbol macro assignment** — users drop a "+" onto any control to bind it to the XY axes. Grainferno's drag-to-assign macros are the same idea; keep it.
3. **Performance page vs deep page split** (Portal's Main page vs granular engine pages) — maps directly onto the Play/Design pattern.
4. **One-gesture drama controls**: Portal's instant Reverse switch and heavily animated Dry/Wet. A single "freeze" or "reverse" toggle with a visible visual state change is cheap and delightful.
5. **What to leave behind:** Portal's layered pages, dense modulation sub-screens, and cinematic gradient-heavy rendering conflict with Baby Audio minimalism — keep the flat duotone field, one screen, and fewer, bigger controls.

---

**Summary of caveats:** babyaud.io and several review sites blocked direct fetching, so visual details rest on the Grainferno manual (primary), review excerpts, and knowledge of the plugin screenshots (flagged where inferred). "Anders Kirk Johansen" is unverified as a co-founder; JUCE usage is plausible but unconfirmed; "Crush" is not a Baby Audio product. Baby Audio's own Grainferno (2026) is the elephant in the room — the proposed spec differentiates via the particle-cloud hero visualizer, XY performance control, and a non-fire palette.
