# Murmur (working title) — Granular Synthesis Plugin

A live-input granular instrument with a touchable grain cloud: an effect that
becomes a playable synth the moment you freeze it — wrapped in a friendly,
flat, Baby Audio-style one-screen UI.

Inspired by Output Portal and Audio Damage Quanta; differentiated from both
(and from Baby Audio's own Grainferno) by three pillars:

1. **Live Freeze** — effect ⇄ instrument in one plugin: a rolling buffer
   granulates live input, and one click freezes it into a polyphonic
   MIDI/MPE-playable grain instrument.
2. **Smart grains** — onset/pitch analysis seeds grain placement; one MAGNET
   knob morphs from free scatter to onset-locked.
3. **The grain cloud is the interface** — every particle in the hero
   visualizer is a real grain, and you play the instrument by touching it.

## Documentation

| Doc | Contents |
|---|---|
| [docs/00-product-brief.md](docs/00-product-brief.md) | Decisions: concept, pillars, pricing, milestones, open questions |
| [docs/research/01-competitor-analysis.md](docs/research/01-competitor-analysis.md) | 2025–26 granular market: Portal, Quanta 2, Grainferno, Fragments, Novum, GrainDust, XStream… feature gaps, ranked differentiators, pricing |
| [docs/research/02-technical-architecture.md](docs/research/02-technical-architecture.md) | Framework comparison (JUCE 8 chosen), granular DSP engine design, modulation architecture, repo/CI/signing plan |
| [docs/research/03-design-language.md](docs/research/03-design-language.md) | Baby Audio design-language teardown + concrete UI spec (palettes, type, knobs, layout, grain-cloud visualizer) |

## Planned stack

- **JUCE 8** (C++20, CMake, Pamplejuce-style repo), custom `juce::Graphics` vector UI
- Framework-free granular engine core with Catch2 tests + offline-render regression tests
- **VST3 + AU + CLAP** at launch (macOS universal + Windows), AAX in milestone 2
- GitHub Actions CI: build matrix, pluginval, ASan/TSan, signing + notarization

## Status

Milestone 0 (repo & CI skeleton) is next — see the milestone table in the
[product brief](docs/00-product-brief.md#8-milestones).
