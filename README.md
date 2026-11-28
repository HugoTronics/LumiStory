<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/lumistory-tagline-dark.svg">
    <img src="assets/lumistory-tagline-light.svg" alt="LumiStory. Create worlds. Live stories." width="560">
  </picture>
</p>

<p align="center"><strong><a href="https://github.com/HugoTronics/LumiStory/releases/download/v0.1.0-beta.1/LumiStory-Setup-0.1.0-beta.1.exe">Download LumiStory Beta 0.1 for Windows</a></strong> · <a href="https://github.com/HugoTronics/LumiStory/releases/tag/v0.1.0-beta.1">Release notes and SHA-256</a></p>

LumiStory is a Windows app for interactive fiction. Create a protagonist, decide what they say and do, and let an AI narrator describe what happens next. Start in an included world or build a setting of your own.

## Two worlds included

| Lumencia Academy | Hero's Chronicle |
| :---: | :---: |
| <img src="assets/lumencia-academy.webp" alt="Lumencia Academy cover" width="300"> | <img src="assets/heros-chronicle.webp" alt="Hero's Chronicle cover" width="300"> |
| Enter the academy through its Opening Ceremony or choose another scenario. | Explore a fantasy setting through one of its opening scenarios. |

## Start a story

1. Run the installer on 64-bit Windows 10 or 11. It offers to install Microsoft Edge WebView2 Runtime if needed.
2. Follow Lumi's setup guide. Choose an Ollama model on your computer or connect a supported online AI provider.
3. Pick a world and an opening, create your protagonist and begin.

<p align="center"><img src="assets/lumi.webp" alt="Lumi, the in-app guide" width="120"></p>

<table>
  <tr>
    <td align="center"><img src="assets/setup.webp" alt="LumiStory setup guide with Lumi" width="440"><br><strong>Setup guide</strong></td>
    <td align="center"><img src="assets/narration.webp" alt="Narration options when creating a story" width="440"><br><strong>Narration settings</strong></td>
  </tr>
</table>

## What you can do

- **Build worlds.** Write characters, locations, lore and openings. Add portraits and test a draft in a separate story. Import or share worlds as `.lumipack` files.
- **Keep a story going.** The journal records events and what your protagonist learns. Relationships develop across scenes, and portraits can change expression during play. Narration and recall vary with the model and its context.
- **Manage your stories.** Stories are stored on your computer. Export one as a `.lumistory` file or make a full backup in **Settings → Data & backups**.
- **Play from another device.** Enable **Local Connect** on your PC and pair a phone or tablet on the same private network. It uses HTTP, so use it on a network you trust.

## AI, updates and this beta

A local Ollama model runs on your computer. Downloads, memory needs and speed depend on the model and your hardware. Online narrators receive your messages and relevant story context. Check your provider's privacy policy and pricing before use. Some providers charge for API usage or require a subscription.

Windows SmartScreen may warn about the installer because it has no Authenticode signature. Compare the download with `SHA256SUMS.txt` on the release page before running it. LumiStory separately verifies its signed update feed and installer checksum and makes a full backup before updating. If you used an earlier `1.0.0-rc.*` candidate, back up your stories and install Beta 0.1 manually.

## Community

[Discord](https://discord.com/invite/cwJdYGsRvA) is the main community space for sharing worlds and meeting other players. Use [GitHub Issues](https://github.com/HugoTronics/LumiStory/issues) for application bugs and suggestions.

The source code will be made available after cleanup, reorganization and documentation.

LumiStory by **YougoY / hugo_117**.
