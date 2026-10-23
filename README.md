# Life — v0.10 beta

Thanks for testing. Life is now in beta: the feature set is in place and the
focus is on polish and stability, but expect some rough edges (see Known
issues below). Ad-hoc signed, not notarised, so there's a one-time Gatekeeper
step on first launch.

Copyright © 2026 Joel Eaton. All rights reserved. This build is provided solely for private testing. It may not be copied, redistributed, published, decompiled, or shared with anyone outside this test. No licence or rights are granted beyond running it to evaluate it. Please don't circulate the files or the download link.

Life 0.10 is unfinished software: there are no factory presets, some features are incomplete or unverified (see Known issues), and it may crash or behave unexpectedly. Please don't use it on anything you can't afford to lose, and save your work often.

**Download:** `Life-0.10-beta.zip` (Apple Silicon, macOS). The previous `Life-0.9.zip` alpha is kept for reference.

## What's new in 0.10

**Interface (from alpha feedback)**
- Larger, easier-to-read text throughout, especially on control labels and values.
- Title Case labels; section headings stay in capitals.
- The UI Scale setting is gone. The window opens at your last size (never larger than your screen), resizes freely, and scrolls on small displays instead of squashing the layout. If you'd set UI Scale in 0.9, it's simply ignored now.
- Channel-strip dials (Reverb, Delay, Pan, Trim) are full size.
- Explanatory subtitles and footnotes removed from every page.

**Pattern engine**
- Changing a macro, the style or a lane setting now re-draws the pattern at the next cycle boundary of each lane (frozen lanes stay put), instead of jumping immediately.
- Evolve → Drift is a new directional drift: each lane's density, swing, accent, fill and complexity slowly walk in a direction. Evolution sets how energetic the walk is; Complexity limits how far it can wander.

**Morph + scenes**
- Scenes now capture the full pattern state (dice, hand-edited steps, per-step velocity and pitch), so recalling a scene brings back the pattern you captured. Saving and reloading a session keeps it too.
- With morph engaged, turning a knob now takes effect immediately as a live override instead of being silently overruled by the scene blend. Overridden knobs show a brighter violet ring.
- A Morph On/Off badge in the footer is visible and clickable from every page.

## Install

The build is ad-hoc signed, not notarised, and the files pick up macOS's download quarantine on the way to you — so macOS will block them on first open until you clear it. This is expected.

1. Unzip and copy the components to:
   - AU → `~/Library/Audio/Plug-Ins/Components/Life.component`
   - VST3 → `~/Library/Audio/Plug-Ins/VST3/Life.vst3`
   - Standalone → wherever you like (e.g. `/Applications`)
2. Clear the download quarantine. Open Terminal and run, adjusting paths if needed:
   ```
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/Components/Life.component
   xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/Life.vst3
   xattr -dr com.apple.quarantine /Applications/Life.app
   ```
3. First launch: if macOS still warns of an unidentified developer, open **System Settings → Privacy & Security** and click **Open Anyway** in the note near the bottom. You only do this once per format.
4. In your DAW, rescan the plug-in list if Life doesn't appear.

Upgrading from 0.9: just replace the old files. Sessions and presets from 0.9 are designed to load in 0.10 (please report it if one doesn't); scenes captured in 0.9 recall as before but don't carry pattern state until you re-capture them.

## Reporting bugs

Please quote the version (**0.10 beta**) in any report, and note whether you were in the plug-in or standalone, and which host. If a patch is involved, save it with sample embedding **on** first — a non-embedded patch points at your local file paths and won't load on another machine.

## Known issues

- No factory presets yet — only user presets (`.lifeinstr` files).
- The pattern re-evaluation, directional drift, scene pattern memory and morph live overrides are new in this release and have had the least testing — flag anything that feels off.
- Novation Launch Control XL 3 template is partial: extra mapping modes are
  deferred pending a MIDI-learn design pass.
- LED feedback to the XL 3 sits behind a flag and may not be fully verified
  in every mode.
- MIDI has only been verified in the Standalone app — hosted-plugin (AU/VST3)
  MIDI behaviour in a DAW is unverified.
- Per-source live input selection (multichannel) is **standalone-only**. In
  a DAW, live-input sources read the shared stereo sidechain instead of a
  per-source channel pick.
- Aux direct-outs are tapped pre-master, so stems will sound noticeably
  drier than the main mix — this is intentional, not a bug. **In the AU
  format specifically**, this exclusivity doesn't apply: Logic/Ableton's AU
  wrapper reports every aux bus as enabled from load regardless of whether
  you've actually routed it, so on AU every source always also sums into
  the main mix even when its aux out is wired up elsewhere. VST3 and
  Standalone behave as designed (a routed aux with "Parallel Out" off pulls
  that source out of main).

Version: 0.10 beta
