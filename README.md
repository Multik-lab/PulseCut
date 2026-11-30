<div align="center">

<img src="assets/banner.jpg" alt="PulseCut Banner" width="100%" />

<br/><br/>

<p><strong>Native Windows desktop app for AI-powered stream & video clipping into Shorts, TikTok, and Reels</strong><br/>
with animated subtitles, custom audio tracks, 5-minute part splitting, and one-click auto-updates.</p>

<p>
  <a href="https://github.com/Multik-lab/PulseCut/releases/latest">
    <img src="https://img.shields.io/github/v/release/Multik-lab/PulseCut?style=for-the-badge&color=AA0808&label=Version" alt="Latest Release" />
  </a>
  <a href="https://github.com/Multik-lab/PulseCut/releases">
    <img src="https://img.shields.io/github/downloads/Multik-lab/PulseCut/total?style=for-the-badge&color=FF2A85&label=Downloads" alt="Downloads" />
  </a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11" />
  <img src="https://img.shields.io/badge/Tauri%20v2-Rust%20%2B%20FFmpeg-FF6B35?style=for-the-badge&logo=rust&logoColor=white" alt="Tauri v2 + Rust" />
</p>

<br/>

<a href="https://github.com/Multik-lab/PulseCut/releases/latest/download/PulseCut_Setup.exe">
  <img src="https://img.shields.io/badge/%E2%AC%87%20%20Download%20PulseCut%20for%20Windows%20(.exe)-AA0808?style=for-the-badge" height="44" alt="Download PulseCut for Windows" />
</a>

<br/><br/>
<sub>All-in-one installer: <code>PulseCut.exe</code>, <code>FFmpeg</code>, and <code>yt-dlp</code> are bundled inside. No browser tabs, no console window, no extra setup.</sub>

</div>

<br/>

## Features

| Module | What It Does |
| :--- | :--- |
| **Studio (AI Moment Finder)** | Download videos from YouTube, Twitch, Rutube, TikTok, or VK — or upload local files. Set custom clip length (`Auto` or `1s – 10m`) and detect highlight moments semantically with **Groq** (`gpt-oss-120b` / `qwen3.8-27b`), OpenRouter, Ollama, or Gemini. |
| **Dynamic Subtitles** | Accurate speech-to-text via **Deepgram Nova-3** or free **Whisper Large v3 Turbo**. Includes 3 subtitle styles (Bold Shadow, Word Highlight, Neon), entrance animations, configurable words per cue (`1–5`), custom RGB color, height, and exact FFmpeg `.ass` burn-in. |
| **5-Minute Parts Slicer** | Automatically split long videos and streams into equal 3 / 5 / 10-minute parts with an editable, mouse-draggable `PART N` overlay and one-click batch MP4 export. |
| **Multi-Track Editor** | Add custom background music/audio with independent volume mixing into MP4, 6 custom text styles, one-click silence jump-cuts, 60 FPS auto-framing, `9:16` / `16:9` / `4:5` / `1:1` formats, and TikTok / Shorts / Reels safe-zone guides. |
| **Themes & Glass Mode** | Full Light & Dark themes with animated wallpapers or custom images, toggleable **Transparent Windows** glass mode with live opacity & blur sliders, and an interactive RGB accent picker. |
| **In-App Auto-Updates** | Built-in GitHub Releases checker — downloads the latest `PulseCut.exe`, updates in place, and relaunches automatically. |

<br/>

## Quick Start

1. Download and run **[PulseCut_Setup.exe](https://github.com/Multik-lab/PulseCut/releases/latest/download/PulseCut_Setup.exe)** (no administrator rights required).
2. Open **PulseCut** from your Desktop and click the gear icon in the top-right corner.
3. Click **Create Key →** next to **Groq** (free, no credit card) and/or **Deepgram** ($200 free starter credit) and paste your API keys.
4. Drop a video file or paste a link in **Studio** and start clipping!

<br/>

<div align="center">
  <sub>Built with Rust + Tauri v2 + FFmpeg · <a href="https://github.com/Multik-lab/PulseCut/releases">All Releases</a></sub>
</div>
