<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
    <img src="assets/header-dark.svg" alt="Derpcat — Audio plugins, open-source samplers, and local-first tools in Rust." width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/DerpcatMusic/KONTRA/stargazers"><img src="https://img.shields.io/github/stars/DerpcatMusic/KONTRA?style=flat-square&colorA=1b1b1b&colorB=5681ff&label=KONTRA%20stars" alt="KONTRA stars"></a>
  <a href="https://github.com/DerpcatMusic/KONTRA/releases"><img src="https://img.shields.io/github/downloads/DerpcatMusic/KONTRA/total?style=flat-square&colorA=1b1b1b&colorB=5681ff&label=KONTRA%20downloads" alt="KONTRA downloads"></a>
  <a href="https://github.com/DerpcatMusic/OpenCam/releases"><img src="https://img.shields.io/github/downloads/DerpcatMusic/OpenCam/total?style=flat-square&colorA=1b1b1b&colorB=5681ff&label=OpenCam%20downloads" alt="OpenCam downloads"></a>
  <a href="https://discord.gg/7hpCbGasQa"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Fv10%2Finvites%2F7hpCbGasQa%3Fwith_counts%3Dtrue&query=%24.approximate_presence_count&label=Discord&suffix=%20online&style=flat-square&colorA=1b1b1b&colorB=5681ff&logo=discord&logoColor=white" alt="Discord online"></a>
</p>

<p align="center">
  <a href="https://github.com/DerpcatMusic/KONTRA/releases/latest"><img src="assets/btn-kontra.svg" alt="Download KONTRA" height="42"></a>&nbsp;
  <a href="https://matari-audio.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-matari-dark.svg"><img src="assets/btn-matari-light.svg" alt="matari-audio.com" height="42"></picture></a>&nbsp;
  <a href="https://www.patreon.com/derpcatmusic"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-patreon-dark.svg"><img src="assets/btn-patreon-light.svg" alt="Patreon" height="42"></picture></a>
</p>

I'm Daniel ([Derpcat](https://derpcatmusic.com)) — music producer and solo developer behind [Matari Audio](https://matari-audio.com). Everything below is native, offline-first, and built without iLok, subscriptions, or cloud accounts.

---

### Flagship — [KONTRA](https://github.com/DerpcatMusic/KONTRA)

**Clean-room open-source sampler for Kontakt and UVI / Falcon libraries, built in pure Rust.**

<a href="https://github.com/DerpcatMusic/KONTRA"><img src="assets/kontra-hero.webp" alt="KONTRA sampler running two instruments" width="100%"></a>

<p align="center">
  <a href="https://github.com/DerpcatMusic/KONTRA/releases/latest/download/KONTRA-windows-x86_64.zip"><img src="https://img.shields.io/badge/Windows%20x64-Download-5681ff?style=flat-square&colorA=1b1b1b" alt="Download Windows"></a>
  <a href="https://github.com/DerpcatMusic/KONTRA/releases/latest/download/KONTRA-macos-universal.pkg"><img src="https://img.shields.io/badge/macOS%20Universal-Download-5681ff?style=flat-square&colorA=1b1b1b&logo=apple&logoColor=white" alt="Download macOS"></a>
  <a href="https://github.com/DerpcatMusic/KONTRA/releases/latest/download/KONTRA-linux-x86_64.zip"><img src="https://img.shields.io/badge/Linux%20x64-Download-5681ff?style=flat-square&colorA=1b1b1b&logo=linux&logoColor=white" alt="Download Linux"></a>
  <a href="https://derpcatmusic.github.io/KONTRA/progress.html"><img src="https://img.shields.io/badge/Progress-Live%20Benchmarks-252525?style=flat-square&colorA=1b1b1b" alt="KONTRA Progress"></a>
</p>

---

### Software & Plugins

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/DerpcatMusic/openbooks"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/openbooks-dark.webp"><img src="assets/openbooks-light.webp" alt="OpenBooks local-first accounting dashboard" width="100%"></picture></a><br>
<strong><a href="https://github.com/DerpcatMusic/openbooks">OpenBooks</a></strong> — Local-first bookkeeping, invoices, and US LLC / Israeli Osek tax forms in one encrypted SQLite file with 28 MCP tools.
</td>
<td width="50%" valign="top">
<a href="https://github.com/Matari-Audio/relay"><img src="assets/relay-bento.webp" alt="RELAY peer-to-peer DAW audio plugin" width="100%"></a><br>
<strong><a href="https://github.com/Matari-Audio/relay">RELAY</a></strong> — Free, open-source peer-to-peer DAW audio streaming over LAN PCM or WebRTC Opus to another DAW or any browser.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://matari-audio.com/korrelate"><img src="assets/korrelate-bento.webp" alt="KORRELATE spectral correlator and correlation spectrum meter" width="100%"></a><br>
<strong><a href="https://matari-audio.com/korrelate">KORRELATE</a></strong> — Spectral correlator and correlation spectrum meter. Fixes mono cancellation and stereo imbalance. Free until Jan 8, 2027.
</td>
<td width="50%" valign="top">
<a href="https://github.com/Matari-Audio/MORF"><img src="assets/morf-bento.webp" alt="MORF GPU UI engine running KORREKT and RELAY" width="100%"></a><br>
<strong><a href="https://github.com/Matari-Audio/MORF">MORF</a> &amp; <a href="https://matari-audio.com/korrekt">KORREKT</a></strong> — Native Vulkan / Metal / D3D11 UI engine for Rust audio plugins, and free 16-band ERB phase alignment.
</td>
</tr>
</table>

### More Open Source

| Project | What it does | Stack |
|---|---|---|
| **[OpenCam](https://github.com/DerpcatMusic/OpenCam)** | Turn your Android phone into a studio PC webcam over Wi-Fi, Tailscale, or USB — HEVC/AV1, 10 WGSL shaders, 0 cloud | Rust · wgpu · Flutter |
| **[moose](https://github.com/Matari-Audio/moose)** | Write an audio plugin once in Rust; ship CLAP, VST3, AU, AAX, and standalone | Rust · SIMD |
| **[BUFFR](https://matari-audio.com/buffr)** | Always-on retrospective recorder for DAW audio (16 ch), MIDI/MPE, and System Audio | Matari Audio |
| **[qfind (Megaman)](https://github.com/DerpcatMusic/qfind)** | Native file, storage, and project manager with instant search | Rust |
| **[linkbeam](https://github.com/DerpcatMusic/linkbeam)** | Free self-hosted smartlinks and presaves for musicians on Cloudflare Workers | TypeScript |
| **[replmode](https://github.com/DerpcatMusic/replmode)** | Persistent Python REPL + FTS5 + Lazy LSP MCP that cuts coding-agent token burn 94%+ | Python · MCP |
| **[PEST](https://github.com/Matari-Audio/PEST)** | End-to-end plugin stress tester for CLAP and VST3 audio plugins | Rust |

---

<p align="center">
  <a href="https://matari-audio.com">Matari Audio</a> ·
  <a href="https://derpcatmusic.com">derpcatmusic.com</a> ·
  <a href="https://discord.gg/7hpCbGasQa">Discord</a> ·
  <a href="https://www.youtube.com/@Derpcat">YouTube</a> ·
  <a href="https://open.spotify.com/artist/62gG39s906xZ5Z7N11K97P">Spotify</a> ·
  <a href="https://www.patreon.com/derpcatmusic">Patreon</a>
</p>
