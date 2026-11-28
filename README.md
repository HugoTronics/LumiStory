<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/lumistory-tagline-dark.svg">
    <img src="assets/lumistory-tagline-light.svg" alt="LumiStory — Create worlds. Live stories." width="560">
  </picture>
</p>

<h3 align="center">A story you play, a world that remembers.</h3>

<p align="center">
  A local-first desktop app for AI-powered interactive fiction and roleplay.<br>
  Create a character, step into a world and decide what happens next.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Release-Beta%200.1-C6A15B?style=flat-square" alt="Beta 0.1">
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-555555?style=flat-square" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/AI-Local%20%26%20online-555555?style=flat-square" alt="Local and online AI">
</p>

<p align="center">
  <strong><a href="https://github.com/HugoTronics/LumiStory/releases/download/v0.1.0-beta.1/LumiStory-Setup-0.1.0-beta.1.exe">Download for Windows</a></strong>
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

Two playable stories are included to get you started. You can also create your own worlds from scratch or import worlds shared by the community.

## Features

| Play your way | Make your world |
| --- | --- |
| **Narrative control** — choose a writing style, reply length and whether the AI may act for your character. | **World editor** — create characters, factions, locations, lore, rules and opening scenarios. |
| **Story memory** — keep a journal of important events, facts and recaps without replacing the original transcript. | **Character portraits** — add portraits and expressions that can change as a scene unfolds. |
| **Relationships & progression** — follow character relationships, objectives and scene details as your story develops. | **Reusable protagonists** — create avatars and bring your own characters into new adventures. |
| **Alternate paths** — retry replies, edit messages and explore different outcomes through story branches. | **Create, test & share** — try your world in a separate test story, then export or import `.lumipack` files. |
| **Your pace** — write freely, add notes for the narrator or use optional reply suggestions when you need inspiration. | **Local Connect** — pair your phone or tablet on the same trusted private network and continue playing while the host PC runs LumiStory. |

<p align="center">
  <img src="assets/live-session.png" alt="LumiStory Beta 0.1 in play, with illustrated dialogue, character portraits, a scene panel and player input" width="700"><br>
  <sub>A live story scene inside LumiStory.</sub>
</p>

Memory, portraits and relationships are designed to help maintain continuity. They can be reviewed and corrected, and their accuracy depends on your chosen model and settings.

## Choose your narrator

LumiStory does not bundle an AI model. Instead, it lets you choose how your narrator runs — and change models later.

| Option | How it works | Cost |
| --- | --- | --- |
| **ChatGPT plan** | Sign in with an eligible ChatGPT account and select an available model. No API key or separate model download. | Uses your ChatGPT plan allowance; usage limits and optional credits apply. |
| **Ollama (local)** | Run an AI model on your own computer. Once installed and downloaded, it can narrate without an internet connection. | No per-message API charge. Speed and model size depend on your hardware. |
| **Online API** | Connect OpenRouter or another supported provider, including OpenAI, Anthropic and compatible endpoints. | Provider-specific pricing; an API key may be required. |

### Already using ChatGPT?

You can use an eligible ChatGPT plan as your narrator directly from LumiStory:

1. Select **Use my ChatGPT plan** in the setup guide, or open **Settings → Providers & models**.
2. Choose **Continue with ChatGPT** and authorize the connection in your browser.
3. Return to LumiStory and select a model available to your account.

This uses your ChatGPT allowance rather than a separately billed OpenAI API key. Model availability and usage limits are controlled by ChatGPT. Optional automatic scene analysis and memory processing can also consume your allowance when enabled.

You can review usage and manage optional credits in [ChatGPT settings](https://chatgpt.com/settings/usage).

### Prefer local or other online models?

- **Local:** install [Ollama](https://ollama.com/download), then let the setup guide detect it and help you choose or download a model.
- **Online API:** create an account with a provider such as [OpenRouter](https://openrouter.ai/), configure its API key and choose a model in LumiStory. Check pricing before playing, as longer replies and additional story analysis can increase usage.

## Getting started

<table>
  <tr>
    <td width="140" align="center"><img src="assets/lumi.webp" alt="Lumi, your in-app guide" width="115"></td>
    <td><strong>Meet Lumi!</strong><br><br>Your little guide introduces the app, helps you connect a narrator and explains the settings along the way. No programming experience needed.</td>
  </tr>
</table>

### 1. Install LumiStory

- Download **[LumiStory-Setup-0.1.0-beta.1.exe](https://github.com/HugoTronics/LumiStory/releases/download/v0.1.0-beta.1/LumiStory-Setup-0.1.0-beta.1.exe)** from the release page.
- Run the installer on 64-bit Windows 10 or 11.
- Microsoft Edge WebView2 Runtime is required; the installer offers to install it if missing.

You do not need Python, Node.js or Git.

### 2. Connect an AI narrator

Open LumiStory, follow Lumi's guide and choose ChatGPT, Ollama or an online API. Complete the setup steps before starting your first story.

<p align="center">
  <img src="assets/setup.webp" alt="LumiStory first-run welcome and setup guide" width="650">
</p>

### 3. Begin your adventure

Select a world and an opening, create your protagonist, choose your narration preferences and start playing. You can adjust your narrator and story settings as you go.

<details>
<summary><strong>Installation notes & troubleshooting</strong></summary>

- The current Windows installer is not Authenticode-signed, so SmartScreen may display a warning. Verify its SHA-256 against `SHA256SUMS.txt` on the [release page](https://github.com/HugoTronics/LumiStory/releases/tag/v0.1.0-beta.1).
- A powerful GPU is not required for online narration; local model performance depends on your computer.
- If a narrator does not respond, check its connection, account limits, API key or local model status.
- If upgrading from a previous `1.0.0-rc.*` candidate, make a full backup and install Beta 0.1 manually.
- Report unresolved issues on GitHub with your app version, narrator type and steps to reproduce. Never include API keys, account tokens or private story content.

</details>

## Your data and privacy

Your stories and worlds are stored on your computer. Export individual stories as `.lumistory` files, or use **Settings → Data & backups** to create and restore a full backup.

Local narration can run offline. Online narration sends your prompt and relevant story context to your chosen provider, whose terms and privacy policy apply. Local Connect uses HTTP and is intended for trusted private networks.

LumiStory verifies its signed update feed and installer checksum, and creates a backup before applying an update.

### Importing older LumiStory stories (v1.6.4)

If you have an individual story exported as a `.zip` by LumiStory's predecessor (Lumencia Story Desk v1.6.4), keep the original file and rename a copy from `.zip` to `.lumistory`. Then use the story import option in LumiStory.

The developer successfully tested this with older exported stories, including stories associated with older world versions. Compatibility with every historical export is not guaranteed. This procedure is for **individual story exports**, not full installation backups or exports from other applications such as OOC. Do not extract or repackage the archive.

## Community & development

LumiStory is in its first public beta. Feedback is welcome, especially on narrative consistency, model compatibility and usability.

- [Join Discord](https://discord.com/invite/cwJdYGsRvA) — share worlds, discuss stories and get help.
- [GitHub Issues](https://github.com/HugoTronics/LumiStory/issues) — report bugs or suggest improvements.
- [Release notes](https://github.com/HugoTronics/LumiStory/releases) — follow new versions and fixes.

### Source code

LumiStory is currently distributed as a compiled Windows application. The source code will be made available after the codebase has been cleaned up, reorganized and properly documented. There is no fixed release date yet.

GitHub's automatically generated source archives contain only the distribution repository files, not the application source. Download the Windows installer to play.

---

<p align="center"><strong>Every adventure begins with a choice.</strong><br><sub>LumiStory by YougoY / hugo_117</sub></p>
