# Ceramic for macOS

[Latest Ceramic download for Apple silicon](https://github.com/jdavies69/ceramic-releases/releases/latest)

Ceramic runs on Apple silicon Macs with macOS 14 or later. Dictation runs locally. See [Releases](https://github.com/jdavies69/ceramic-releases/releases) for published downloads and version notes.

Ceramic checks the signed feed in this repository for updates. Stable is the default channel. Beta users can receive both stable and preview builds. The build number always increases. Choosing Stable again waits for the next newer stable build.

This is a distribution repository. It contains no application source code, signing secrets, or user content. Current trial builds are locally signed and are not notarized by Apple. Only install a release if you trust its source.

## First launch

1. Download the Ceramic ZIP from the latest release and unzip it. Move Ceramic.app to Applications and open it.
2. This build is locally signed and has no Apple notarization. macOS may block the first launch. Only if you trust this download, use System Settings → Privacy & Security → Open Anyway after trying to open it. Managed Macs may prevent this.
3. Open the Ceramic menu bar icon → Settings → Models. Download speech for dictation. Vision is optional. Allow microphone and Accessibility access for dictation into other apps.
4. Try the practice field. For future releases, use the Ceramic menu → Software Updates. Stable and daily checks are enabled by default.

Choose the Ceramic ZIP under Assets. The GitHub-generated source archives contain only the distribution repository.
