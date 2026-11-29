# Changelog

## 1.0.6 (Stereo 1.0.4) — for the MOD beta store

- `mod:brand "NHE"` and `mod:label` in both plugins' TTL, so MOD units show a short brand that fits
  their 16-character limit (from João at MOD, PR #4).
- `bin/` is no longer in git (it's in `.gitignore`). It held local builds, and `make install` copied
  the macOS `nhe-taj-mahal_dsp.dylib` from it into every MOD bundle. `make` recreates `bin/`.
- Manual rebuilt for the new versions. No change to the sound.

## 1.0.5 (Stereo 1.0.3) — unreleased

- **User manual** inside both plugins: a 4-page PDF behind MOD's "See documentation" button
  (the ⓘ on the pedal, or the plugin's entry in the plugin bar). Quick start, every control,
  On/Off and Tails, the seven presets, the stereo version, tips. One file serves both plugins
  (`bundle/nhe-taj-mahal.lv2/modgui/manual.pdf`, linked as `modgui:documentation` in both
  `modgui.ttl` files; the stereo build copies the mono `modgui/` folder). Built by
  `tools/make_manual.py`, which reads the versions and presets from the source.
- **Port groups** in the plugin's settings, in the order of the panel: Reverb (Pre-delay, Decay,
  Diffusion), Chorus (Speed, Depth, Feedback), Output (Dry Level, Reverb Level, Vintage, Tails).
  Zynthian's parameter pages and DAW hosts (VST3, AU, CLAP) group them the same way. Each group has
  an `lv2:index`, which MOD OS 1.14 sorts by; older mod-ui (1.13, pi-Stomp, MODEP) lists them in
  reverse. Suggested by Maarten (Zynthian).
- "Direct" is now called **Dry Level** in hosts, to match the panel. Same port (`direct`), so saved
  pedalboards, presets and automation are unaffected.
- No change to the sound.

## 1.0.4 (Stereo 1.0.2) — unreleased

- Presets no longer set the mix (Direct, Reverb Level): loading one keeps your dry/wet balance.
  Same rule as every NHE plugin. The reverb settings themselves are unchanged.
- VST3, AU and CLAP start at Direct 99 / Reverb Level 50, which suits a DAW insert. MOD (LV2) keeps
  the 1988 preset's 100% wet start.
- AU: knobs are no longer whole-number ("indexed") parameters, so GarageBand and Logic show their
  values instead of 0.0. VST3 and CLAP keep stepped knobs.
- Desktop builds come from the NHE Plugin Factory, which also fixes two DPF AU bugs (a mono-in
  plugin failing `auval`'s connection test; the host's bypass button not following the Bypass control).

### X11 GUI (both plugins)

- Optional X11 GUI for Linux LV2 hosts (Zynthian, Carla, Ardour, Jalv), contributed by Maarten:
  `make X11UI=1`. It draws the MOD face's artwork and scales with the window. One source serves
  both plugins (the stereo build shifts its ports by one and uses its STEREO panel).
- Release zips for linux-arm64 (Zynthian, 64-bit Pi OS) include it, built by the NHE Plugin Factory.
- `tools/check_x11ui.py` checks the GUI's control table against the TTL and the face CSS.
- MOD builds and desktop builds are unaffected by it; `bundle/` is unchanged.

## 1.0.3 (Stereo 1.0.1) — 2026-11-11

- Preset names are now listed in `manifest.ttl` as well as `presets.ttl` (`rdfs:label`, as DPF writes them), so a host can show the names without opening the presets file. Same presets, same sound.

## Desktop builds — unreleased (both plugins)

- DPF updated to 4238e1c (Oct 2025), which adds the AU target.
- `make desktop` builds VST3 and CLAP, plus AU on macOS (`make desktop NAME=nhe-taj-mahal-stereo`
  for the stereo plugin). `make` still builds the LV2 for MOD.
- Factory presets are also built into the plugin source, so VST3, AU and CLAP hosts list them.
  MOD keeps reading `presets.ttl`; `tools/tmtest.py` fails if the two drift apart.
- Buffers are sized for the host's actual sample rate (up to 384 kHz). Before, anything above
  96 kHz was clamped, which halved the pre-delay and decay at 176.4/192 kHz.
  LV2 output at 44.1, 48 and 96 kHz is bit-identical to 1.0.2.
- Permanent desktop IDs: maker `Nhzn`; plugins `TjMh` (mono) and `TjMs` (stereo).

## Taj Mahal Stereo 1.0.0 — unreleased

- New plugin in the same repo: **Taj Mahal Stereo** (`https://github.com/Kiwooky/NHE-Taj-Mahal/stereo`,
  bundle `nhe-taj-mahal-stereo.lv2`), stereo in, stereo out, with its own package file
  `mod-plugin-builder/nhe-taj-mahal-stereo/nhe-taj-mahal-stereo.mk`.
- Same source as the mono plugin (`#if DISTRHO_PLUGIN_NUM_INPUTS == 2`): one chorus line per input,
  left into tank half A, right into half B, dry kept per side. The same signal on both inputs gives
  the mono plugin's output exactly, so there's no input-mode switch.
- Same controls and seven factory presets; the face is Niels's stereo panel (STEREO badge by the maker name).
- Free and MIT like the mono plugin. `tools/tmtest_stereo.py` tests it (native and Duo).
- The mono plugin's output is unchanged (checked bit for bit against 1.0.2); its strings moved into
  `DistrhoPluginInfo.h` so both builds share one source.

## 1.0.2 — 2026-10-11

- Retina face: every image is now 2x and full colour, drawn at the same 600 x 350 size.
  - Knob: 65 frames of 124 px built from the new static body and moving knurl/marker layers
    (`assets/source/knob_*@2x.png`, `tools/knob_strip_layers.py`). Replaces the 256-colour strip.
  - Background: face v4 at 1200 x 700. Buttons: v2 at 2x (strip 380 x 58).
  - Screenshot and thumbnail re-rendered in full colour; `tools/render.py` no longer reduces to 256 colours.

## 1.0.1 — 2026-10-04

- Seven factory presets: Taj Mahal (1988 factory), The size of the universe, Big empty room,
  Negative reflections, Houses of Worship, No place too big, Spacy strummer. They set every
  knob and switch except bypass, so loading one never switches the effect on or off.

## 1.0.0 — 2026-10-04

First release under its own identity (URI `https://github.com/Kiwooky/NHE-Taj-Mahal`,
bundle `nhe-taj-mahal.lv2`, maker New Horizon Electronics). Carries everything from the
cookbook prototype (`urn:mod-cookbook:taj-mahal`, v1.0.0–1.0.2):

- Chorused hall reverb modelled on the "Taj Mahal" factory preset: stereo triangle-LFO chorus
  with feedback, pre-delay up to 140 ms, diffused figure-eight tank, knobs on the original's
  0–99 / 0–9 scales with the preset as defaults.
- Vintage mode: 16-bit tank storage and gentle saturation (about 1 % THD at full scale).
- Bypass handled in the plugin, with a Tails switch: ring out, or cut and clear.
- Pedal face (600 × 350) with a knurled knob that turns under fixed lighting.

Changes since the prototype:

- Controls now take effect from the very first audio block: no pre-delay glide or bypass
  fade when a pedalboard loads.
- Vintage and Tails use MOD's switch widget, so a click always toggles them.
