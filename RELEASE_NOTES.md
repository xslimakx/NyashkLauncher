# Nyashk Launcher v1.1.4

- SyntiTyzer is now updated from the new repository `xslimakx/SyntiTyzer` (formerly NyashkSynth).

# Nyashk Launcher v1.1.3

- NyashkSynth is now called **SyntiTyzer**: a new `SyntiTyzer.vst3` bundle, new photos and description (including the themes with pictures). If you have the old `NyashkSynth.vst3` installed, the launcher shows an update and removes the old bundle when installing, so the DAW does not end up with two copies of the same plugin. Old projects open with SyntiTyzer.

# Nyashk Launcher v1.1.2

- New photos and descriptions for Opto, Pre, Air and Channel (modern analog design).
- Updated launcher screenshot in the README.

# Nyashk Launcher v1.1.1

One app to install and update all Nyashk plugins (NyashkSynth, NyashkOpto, NyashkTune).

- Plugin list by category with installed and latest version, and an "update available" badge
- Check for updates, update one plugin, update the selected ones or all at once
- Install any older or newer version from a dropdown (downgrade is the same menu)
- Release notes ("What's new since your version") come straight from GitHub Releases
- Downloads from GitHub, verified with the SHA-256 checksum; the old version is only replaced once the new one is fully unpacked
- Settings: plugin folder (with Browse), startup check, pre-releases, optional GitHub token, cache
- Small single-file app for Linux, Windows and macOS
- Checks for a new launcher version too: one click downloads it, replaces itself and restarts
- Re-checks plugins in the background while open (interval in Settings) and shows a desktop notification; the window title shows the number of pending updates
- Plugin preview pictures on the cards and a page for every plugin: gallery, description, features and full release history

## What's new in 1.1.0
- Five new plugins: NyashkChannel, NyashkEQ, NyashkAir, NyashkPre, NyashkMeter.
- New "Analysis" category.
- The plugin list now comes from `plugins.json` on GitHub: new plugins no longer need a launcher update.
- Rounded app icon.

## 1.1.1
- Preview pictures are refreshed when they change on GitHub (they were cached forever before).
- A plugin rebuilt under the same version tag is now detected (by checksum) and shown as "Update available".
- Fixed: after a launcher update "Restart now" started the old copy (Linux: nothing started, Windows: the .old file). It now restarts the updated launcher.
