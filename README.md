<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ceramic-dark.png">
    <img src="assets/ceramic-light.png" width="350" alt="Ceramic">
  </picture>
</p>

<p align="center"><strong>Dictate text, open apps, and navigate your Mac by voice.</strong></p>

<h2 align="center"><a href="https://github.com/jdavies69/ceramic-releases/releases/latest">Download Ceramic for Mac ↓</a></h2>

<p align="center">
  Apple silicon · macOS 14 or later · Latest stable release<br>
  Choose the <strong>Ceramic ZIP</strong> file under <strong>Assets</strong>.<br>
  <a href="https://github.com/jdavies69/ceramic">View source on GitHub</a> · <a href="https://github.com/jdavies69/ceramic/blob/main/LICENSE">MIT license</a> · <a href="https://github.com/jdavies69/ceramic/blob/main/Guide.md">User guide</a>
</p>

## Ask an AI assistant to install Ceramic

Copy this prompt into your assistant of choice.

```text
Help me install Ceramic from
https://github.com/jdavies69/ceramic-releases
Check compatibility. Use only the official Ceramic app ZIP
from the latest stable release. Before opening it, match its
SHA-256 to GitHub’s asset digest. Stop if you can’t verify it.
Move Ceramic.app to Applications and confirm the version.
Leave permissions and security prompts to me. Never bypass
macOS protections. Without Mac access, guide me step by step.
```

## Install it yourself

1. Open the [latest stable release](https://github.com/jdavies69/ceramic-releases/releases/latest). Under **Assets**, download the Ceramic ZIP. Skip the updater’s `.delta` file and GitHub’s source archives.
2. Unzip the download, move **Ceramic.app** to **Applications**, then open it.
3. **Ceramic is locally signed and hasn’t been notarized by Apple.** If macOS blocks it, use **System Settings → Privacy & Security → Open Anyway** only if you trust the download. A managed Mac may prevent this.
4. Open Ceramic from the menu bar. Allow **Microphone** for speech and **Accessibility** to type and control apps. Speech recognition is included as of version 1.2.0.

## Try it

Click in a note, hold **Control + Option**, say “Can we meet tomorrow question mark” and release. You should see **Can we meet tomorrow?**

Choose **Background** for control or **Guide** for instructions. Hold **Control + Option + C** to give one command, even in a text field.

| Say | What happens |
| --- | --- |
| “Open Safari” | Safari comes to the front. |
| “Scroll down” | The page scrolls down. |
| “Press Command T” | Safari opens another tab. |

Double-tap **Control + Option** for hands-free dictation or commands. Say **“Stop listening”** to end it, or press **Escape** twice. Find more examples in **Settings → Commands**.

## Privacy and updates

Dictation runs on your Mac. Direct commands work without an AI account. Planning can send command text and recent context to ChatGPT if you’re signed in through Codex. You can turn it off in **Settings → Connections**. Cloud vision is off by default. If you enable it, Ceramic asks before sharing a screenshot with ChatGPT. Check what’s visible first. A screenshot can include the entire active display.

Captions, commands and review cards can appear in screen shares. Visual assistance uses **Screen Recording** permission. The optional Dexter vision model requires macOS 27 or later.

Ceramic checks for updates daily by default. To check now, choose **Ceramic → Software Updates → Check for Updates** in the menu bar.

This repository hosts [downloads and release notes](https://github.com/jdavies69/ceramic-releases/releases) and the signed update feed. For the app source, tests and build instructions, visit [jdavies69/ceramic](https://github.com/jdavies69/ceramic). Choose the [source tag](https://github.com/jdavies69/ceramic/tags) matching your release. GitHub’s automatic source archives on this downloads page contain only this distribution repository.
