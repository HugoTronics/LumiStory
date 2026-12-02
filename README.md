<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/lumistory-tagline-dark.svg">
    <img src="assets/lumistory-tagline-light.svg" alt="LumiStory — Create worlds. Live stories." width="560">
  </picture>
</p>

<h3 align="center">A story you play, a world that remembers.</h3>

<p align="center">
  A local-first app for AI-powered interactive fiction and roleplay on Windows and Android.<br>
  Create a character, step into a world and decide what happens next.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Release-Beta%200.1-C6A15B?style=flat-square" alt="Beta 0.1">
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-555555?style=flat-square" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/Platform-Android-555555?style=flat-square" alt="Android">
  <img src="https://img.shields.io/badge/AI-Local%20%26%20online-555555?style=flat-square" alt="Local and online AI">
</p>

<p align="center">
  <strong><a href="https://github.com/HugoTronics/LumiStory/releases/download/v0.1.0-beta.2/LumiStory-Setup-0.1.0-beta.2.exe">Download for Windows</a></strong>
  &nbsp;·&nbsp;
  <strong><a href="https://github.com/HugoTronics/LumiStory/releases/download/v0.1.0-beta.2/LumiStory-0.1.0-beta.2-2.apk">Download for Android</a></strong>
  &nbsp;·&nbsp;
  <a href="https://github.com/HugoTronics/LumiStory/releases">Releases</a>
  &nbsp;·&nbsp;
  <a href="https://discord.com/invite/cwJdYGsRvA">Discord</a>
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#choose-your-narrator">AI narrators</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#your-data-and-privacy">Privacy</a> ·
  <a href="#community--development">Community</a>
</p>

---

## More than a chat with a character

In LumiStory, you play the protagonist while the AI narrates the world around you: its people, their reactions and the consequences of your choices. There is no fixed route through the story.

> **You:** I leave the letter on the table and quietly walk out of the room.
>
> **Narrator:** Behind you, the conversation falls silent. Someone unfolds the letter. By the time you reach the stairs, you hear footsteps following you.

That is the basic idea. Your next move is up to you.

Two playable worlds are included to get you started. You can also create your own worlds from scratch or import worlds shared by the community.

## Features

| Play your way | Make your world |
| --- | --- |
| **Narrative control** — choose a writing style, reply length and whether the AI may act for your character. | **World editor** — create characters, factions, locations, lore, rules and opening scenarios. |
| **Story memory** — keep a journal of important events, facts and recaps without replacing the original transcript. | **Character portraits** — add portraits and expressions that can change as a scene unfolds. |
| **Relationships & progression** — follow relationships, objectives, scene details and the passage of time, including the date and weather. | **Reusable protagonists** — create avatars and bring your own characters into new adventures. |
| **Alternate paths** — retry replies, edit messages and explore different outcomes through story branches. | **Create, test & share** — try your world in a separate test story, then export or import `.lumipack` files. |
| **Your pace** — write freely, add notes for the narrator or use optional reply suggestions when you need inspiration. | **Play on Windows or Android** — use the standalone mobile app, or use Local Connect to access a running Windows instance on a trusted private network. |

<p align="center">
  <img src="assets/live-session.png" alt="LumiStory Beta 0.1 in play, with illustrated dialogue, character portraits, a scene panel and player input" width="700"><br>
  <sub>A live story scene on Windows.</sub>
</p>

<p align="center">
  <img src="assets/apk-live-session.jpg" alt="LumiStory on Android, with an illustrated story, character expression and touch-friendly player input" width="290"><br>
  <sub>The same storytelling experience in the standalone Android app.</sub>
</p>

Memory, portraits and relationships are designed to help maintain continuity. They can be reviewed and corrected, and their accuracy depends on your chosen model and settings.

## Choose your narrator

LumiStory does not bundle an AI model. Instead, it lets you choose how your narrator runs — and change models later.

| Option | How it works | Availability |
| --- | --- | --- |
| **Online API** | Connect OpenRouter or another supported provider, including OpenAI, Anthropic and compatible endpoints. Provider charges and usage limits apply. | Windows and Android |
| **Ollama (local)** | Run an AI model on your own computer, with no per-message API charge. Speed and model size depend on your hardware. | Windows |
| **ChatGPT connection** | A sign-in option is present in the app, only with premium account. | Windows and Android |

- **Local:** install [Ollama](https://ollama.com/download), then let the setup guide detect it and help you choose or download a model.
- **Online API:** create an account with a provider such as [OpenRouter](https://openrouter.ai/), enter its API key and choose a model in LumiStory. Check pricing before playing, as longer replies and additional story analysis can increase usage.

Android runs the story engine on the phone itself, but uses an online provider for AI narration. No PC connection is required. An offline demo narrator is also available for trying the interface.

## Getting started

<table>
  <tr>
    <td width="140" align="center"><img src="assets/lumi.webp" alt="Lumi, your in-app guide" width="115"></td>
    <td><strong>Meet Lumi!</strong><br><br>Your little guide introduces the app, helps you connect a narrator and explains the settings along the way. No programming experience needed.</td>
  </tr>
</table>

### 1. Install LumiStory

| Platform | Download | Requirements |
| --- | --- | --- |
| Windows | **[Download Windows installer](https://github.com/HugoTronics/LumiStory/releases/download/v0.1.0-beta.2/LumiStory-Setup-0.1.0-beta.2.exe)** | Windows 10 or 11, 64-bit |
| Android | **[Download Android APK](https://github.com/HugoTronics/LumiStory/releases/download/v0.1.0-beta.2/LumiStory-0.1.0-beta.2-2.apk)** | Android 8 or later, ARM64, up-to-date Android System WebView |

**Windows:** run the downloaded installer and follow its instructions. It offers to install Microsoft Edge WebView2 Runtime if needed.

**Android:** open the downloaded APK on your phone. If asked, allow installation from the browser or file manager you used and confirm. The first launch may take a little longer while the included worlds are installed. No PC is needed.

You do not need Python, Node.js or Git. The other files on the [release page](https://github.com/HugoTronics/LumiStory/releases/tag/v0.1.0-beta.2) are optional integrity checks and GitHub-generated archives, not additional installers.

### 2. Connect an AI narrator

Open LumiStory, follow Lumi's guide and connect a supported online provider, or choose Ollama on Windows. Complete the setup steps before starting your first story.

<p align="center">
  <img src="assets/setup.webp" alt="LumiStory first-run welcome and setup guide" width="650">
</p>

### 3. Begin your adventure

Select a world and an opening, create your protagonist, choose your narration preferences and start playing. You can adjust your narrator and story settings as you go.

<details>
<summary><strong>Installation notes & troubleshooting</strong></summary>

- The Windows installer is not Authenticode-signed, so SmartScreen may display a warning. The Android APK is signed and installed directly rather than through Google Play.
- Optional: the [release page](https://github.com/HugoTronics/LumiStory/releases/tag/v0.1.0-beta.2) includes SHA-256 files for checking download integrity.
- A powerful GPU is not required for online narration; local model performance depends on your computer.
- If a narrator does not respond, check its connection, account limits, API key or local model status.
- Back up your stories before updating or uninstalling. Older beta, development and release-candidate saves are not guaranteed to be compatible.
- Report unresolved issues on GitHub with your app version, narrator type and steps to reproduce. Never include API keys, account tokens or private story content.

</details>

## Your data and privacy

Your stories and worlds are stored on your device. Export individual stories as `.lumistory` files, or use **Settings → Data & backups** to create and restore a full backup.

Local narration on Windows can run offline after model setup. Online narration sends your prompt and relevant story context to your chosen provider, whose terms and privacy policy apply. Local Connect uses HTTP and is intended for trusted private networks.

LumiStory verifies signed update information and download integrity, and creates a backup before applying an update. You can transfer individual stories (`.lumistory`) and worlds (`.lumipack`) between Windows and Android manually. Automatic cross-device synchronization is not included.

**On Android, uninstalling the app removes its local data.** Save a backup outside the app before uninstalling or changing phones.

### Beta compatibility

This beta is under active development. Compatibility with older releases, development builds, backups and exports is not guaranteed. Keep your original exports and backups.

## Community & development

LumiStory is in its first public beta. Feedback is welcome, especially on narrative consistency, model compatibility and usability.

- [Join Discord](https://discord.com/invite/cwJdYGsRvA) — share worlds, discuss stories and get help.
- [GitHub Issues](https://github.com/HugoTronics/LumiStory/issues) — report bugs or suggest improvements.
- [Release notes](https://github.com/HugoTronics/LumiStory/releases) — follow new versions and fixes.

### Source code

LumiStory is distributed as a compiled Windows and Android application. This repository is for downloads, announcements and player feedback. The application source code is not included.

The source code will be made available once the codebase cleanup and engine optimization are complete. There is currently no planned release date.

GitHub's automatically generated source archives contain only the distribution repository files. To play, download the Windows installer or Android APK.

---

<p align="center"><strong>Every adventure begins with a choice.</strong><br><sub>LumiStory by YougoY / hugo_117</sub></p>
