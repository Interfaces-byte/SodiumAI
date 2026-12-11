<div align="center">

<img src="assets/banner.svg" alt="Sodium AI — One interface. Endless possibilities." width="100%">

<br>

An open-source AI app built on a **BYOK** (*Bring Your Own Key*) model.<br>
Choose a provider, add your own API key, and every model it offers is unlocked.

<br>

<a href="../../releases/latest"><img src="assets/download.svg" alt="Download the Sodium AI APK" width="280"></a>

<br><br>

[**Features**](#-features) &nbsp;•&nbsp; [**Installation**](#-installation) &nbsp;•&nbsp; [**Providers**](#-supported-providers) &nbsp;•&nbsp; [**Roadmap**](#-roadmap) &nbsp;•&nbsp; [**Contributing**](#-contributing)

</div>

<br>

## 💚 Overview

**Sodium AI** is a single, unified interface for working with modern AI models. Instead of locking you into one vendor, Sodium connects to the provider of your choice using **your own API key**, fetches the models available on your account (free and paid), and lets you chat, generate images, and role-play from one app.

> 🔒 **Privacy by design.** Your API key is stored on your device and sent directly to the provider you select. Sodium does not route your key through an intermediary server.

> 🧪 **Alpha release.** Sodium AI is under active development. Expect rapid changes and the occasional rough edge, and please report anything you find.

<br>

## 🚀 Installation

<div align="center">
<img src="assets/flow.svg" alt="Install the APK, connect a provider, start creating" width="100%">
</div>

<br>

### Requirements

| | |
|:--|:--|
| **Platform** | Android 7.0 (API 24) or newer |
| **Version** | 1.0.0 (Alpha) |
| **Package** | `com.webapp.sodiumai` |
| **Size** | ≈ 9.7 MB |
| **Interface language** | Indonesian |
| **API key** | Required — from any [supported provider](#-supported-providers) |

### Install on Android

1. Open the **[latest release](../../releases/latest)** and download `SodiumAI-1.0.0-alpha.apk`.
2. Open the downloaded file. If Android asks, allow your browser or file manager to **install unknown apps**.
3. Tap **Install**, then open **Sodium AI**.
4. Choose a provider, paste your API key, and tap **Connect**.

### ⚠️ If a security or "Scan app" prompt appears

While downloading or installing, Android or Google Play Protect may show a **"Scan app"** or similar security prompt. **This is expected, and you can go ahead and download and install the app.**

Sodium AI is currently in **alpha** and is distributed directly through GitHub rather than the Google Play Store, so it has not yet been through Play Protect's review process. We are working to change that: we will keep developing Sodium AI to the highest standard until it is fully integrated with **Google Play**.

For your peace of mind:

- Only download Sodium AI from this repository's **Releases** page.
- Optionally verify your download against the checksum below.

<details>
<summary><b>🔐 Verify your download (SHA-256)</b></summary>

<br>

```text
25c4f96253fa19e7544cb9ce9a24c330f5628dd47072142de73d00846e0f5076  SodiumAI-1.0.0-alpha.apk
```

On Linux or macOS run `sha256sum SodiumAI-1.0.0-alpha.apk`. On Windows PowerShell run `Get-FileHash .\SodiumAI-1.0.0-alpha.apk -Algorithm SHA256`. The output must match the value above exactly.

</details>

<br>

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 💬 Chat

- Live model list with one-tap refresh
- Filter by free or paid, provider, context size, and capability (image generation, vision, video, audio, tools, reasoning)
- Sort by newest, cheapest, largest context, or A–Z
- Add custom models manually
- **Temporary chats** with no history and no memory
- **Model comparison** side by side
- Pin, edit, regenerate, and branch messages
- **Artifacts** for live code previews
- Image and file attachments
- Export to JSON, Markdown, or plain text

</td>
<td width="50%" valign="top">

### 🎨 Imagine

- **Text-to-image** generation
- **Image-to-image** editing
- Two-stage pipeline: a reader model interprets your request, then an image model creates the result
- Automatic prompt refinement
- Aspect ratios from 1:1 to 21:9
- 1K, 2K, and 4K output
- 1–4 images per request
- Gallery with prompt reuse and download

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🦌 Rusa (Role-play)

- Create characters with personality, backstory, scenario, opening message, and story rules
- Build manually, import, pick from the gallery, or **generate with AI**
- One-tap **prompt enhancement**
- Import and export characters

</td>
<td width="50%" valign="top">

### 🌐 Web Search & Web Read

- Many search and page-reading providers, including free options
- Tavily, Brave, Serper, Exa, Firecrawl, Jina, Mojeek
- Wikipedia, Hacker News, OpenAlex, Crossref, Stack Exchange
- Add your own custom search provider

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧠 Memory & Projects

- Automatic memory you can view, edit, and delete
- Global or per-project scope
- **Projects** with isolated chats, files, instructions, and memory
- Prompt library
- Built-in and custom plugins

</td>
<td width="50%" valign="top">

### 🎛️ Personalization

- Light, dark, and black themes
- Plain, gradient, liquid, or custom wallpaper backgrounds
- Sidebar or bottom-dock navigation
- Performance mode and reduced animations
- **Kids Mode** (PIN-protected) and **NSFW Mode (18+)**, each optional

</td>
</tr>
</table>

<br>

## 🔌 Supported Providers

Every provider uses an OpenAI-compatible API.

| | | | |
|:---|:---|:---|:---|
| OpenRouter | OpenAI | Google Gemini | Groq |
| DeepSeek | Mistral | xAI | Together AI |
| Hugging Face | Cerebras | SambaNova | Fireworks AI |
| DeepInfra | Hyperbolic | NVIDIA NIM | SiliconFlow |
| Moonshot (Kimi) | Alibaba Qwen | Chutes | Ciora AI |
| SumoPod AI | Neosantara | Kiosapi.id | Ollama (local) |

A **Custom (OpenAI-compatible)** option lets you point Sodium at any endpoint using your own Base URL.

> Paid models are available only when your account with the selected provider has credit.

<br>

## 🗺️ Roadmap

- [x] Alpha release as a direct-download Android APK
- [ ] Wider device testing and stability improvements
- [ ] Play Protect-ready builds
- [ ] **Google Play Store release**
- [ ] English interface

<br>

## 🌐 Web Preview

A browser-based preview of the Sodium AI interface is hosted through GitHub Pages and is intended for **previewing the design only**. The **Android APK is the official way to use Sodium AI.**

<br>

## 📁 Repository Structure

```text
.
├── assets/        # README artwork (banner, diagram, download button, logo)
├── index.html     # Web preview served via GitHub Pages
├── LICENSE        # Apache License 2.0
└── README.md
```

<br>

## 🔐 Security & Privacy

- Never share your API key, and revoke it from your provider's dashboard if you suspect it has been exposed.
- Your key stays on your device and is sent only to the provider you choose.
- Content filters of the underlying models and providers still apply, including when NSFW Mode is enabled.

<details>
<summary><b>Android permissions</b></summary>

<br>

The app declares permissions for network access, camera, microphone, location, notifications, biometrics, and storage. Android requests sensitive permissions at the moment a related feature needs them, and you can deny or revoke any of them in **Settings → Apps → Sodium AI → Permissions**.

</details>

<br>

## 🐞 Reporting Issues

Found a bug or have an idea? Please [open an issue](../../issues) and include your device model, Android version, and the app version (1.0.0 Alpha). Screenshots help a lot. Never include your API key.

<br>

## 🤝 Contributing

Contributions are welcome.

1. Fork this repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a Pull Request

<br>

## ☕ Support the Project

If Sodium AI is useful to you, you can support its development on **[Saweria](https://saweria.co/BugDawg)**.

<br>

## 📄 License

Released under the [Apache License 2.0](LICENSE).

<br>

<div align="center">

Made with 💚 by **Interfaces**

<img src="assets/logo.svg" alt="Sodium" width="40">

</div>
