<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.png">
  <img src="assets/banner-light.png" width="820" alt="Arthur Godart — 16 years old, Montréal, Canada">
</picture>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=4ADE80&center=true&vCenter=true&width=620&lines=16-year-old+developer+in+Montr%C3%A9al%2C+Canada;Game+engines+in+C%2B%2B;Desktop+tools+in+Rust+and+C%23;Everything+written+from+scratch" alt="Arthur Godart: 16-year-old developer in Montréal, Canada. Game engines in C++, desktop tools in Rust and C#.">

[![Portfolio](https://img.shields.io/badge/Portfolio-artleboss2.github.io-4ade80?style=for-the-badge&logo=githubpages&logoColor=0d1117)](https://artleboss2.github.io)
[![Email](https://img.shields.io/badge/Email-agodart.ca%40gmail.com-ea4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:agodart.ca@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Artleboss2-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Artleboss2?tab=repositories)
<img src="https://img.shields.io/badge/Montr%C3%A9al-Canada-38bdf8?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Montréal, Canada">
<img src="https://img.shields.io/badge/Age-16-a78bfa?style=for-the-badge" alt="Arthur Godart is 16 years old">

</div>

---

```bash
$ whoami
> Arthur Godart, 16 years old, Montréal, Canada.
> Known on GitHub as artleboss2.
> I write game engines, emulators and desktop tools for modest machines.
> Rule I never break: measure it, then write the number in the README.
```

I am **Arthur Godart** (`artleboss2`), a **16-year-old developer** from **Montréal, Québec, Canada**.
I write software from scratch — no engine, no framework, no dependency — for computers that other software left behind.
My test bench is an 8 GB ThinkPad X250 with old graphics drivers. If a project cannot run there, it is not done.

---

## 🏆 Best projects

<div align="center">

<a href="https://github.com/Artleboss2/ApexCore"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Artleboss2&repo=ApexCore&theme=github_dark&hide_border=true" width="390" alt="ApexCore — C++20 game engine and software renderer by Arthur Godart"></a>
<a href="https://github.com/Artleboss2/Glyphi"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Artleboss2&repo=Glyphi&theme=github_dark&hide_border=true" width="390" alt="Glyphi — local-first AI coding usage dashboard by Arthur Godart"></a>
<a href="https://github.com/Artleboss2/Veyra"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Artleboss2&repo=Veyra&theme=github_dark&hide_border=true" width="390" alt="Veyra — lightweight Android emulator for Windows by Arthur Godart"></a>
<a href="https://github.com/Artleboss2/unslop-cli"><img src="https://github-readme-stats.vercel.app/api/pin/?username=Artleboss2&repo=unslop-cli&theme=github_dark&hide_border=true" width="390" alt="Unslop — prompt compiler in Rust by Arthur Godart"></a>

</div>

### ApexCore — a game engine with no dependency

A renderer and a game engine in C++20. No OpenGL, no GLFW, no GLM, no stb, no shader.
The rasterizer writes pixels into the window memory on the CPU, so a driver stuck at OpenGL 4.4 cannot stop it.
It ships three complete games (2D platformer, first-person aim trainer, 3D driving simulator), a scene editor and an installer.

### Glyphi — your AI coding usage, on one scale

A desktop dashboard for AI coding tools. It reads the logs these tools already write on your disk and shows tokens, limits and cost.
Local-first: no account, no browser extension, no traffic proxied.
Writes to Rust + WebView2 in v0.6.0, which cut the memory from 503 MB (Electron) to a fraction of that.

### Veyra — Android 9 on Windows, in a 165 KB shell

A C# controller that starts a stock QEMU Android-x86 machine and drives it over adb.
It audits an `.apk` first (binary manifest, resource table, DEX headers, ABIs, signature), then installs and runs it.
No cloud, no account, no WebView. Working set stays around 52 MB while the guest machine runs.

---

## 📌 Project status

Status comes from the code and the releases, not from the goals.

| Project | State | What proves it |
|---------|-------|----------------|
| [**ApexCore**](https://github.com/Artleboss2/ApexCore) | ✅ **Finished** — `v1.0.0` | Stable release on 13 Dec 2026, 3 games and an editor, ~9,900 lines of C++, one static library, 3.2 MB executable |
| [**Glyphi**](https://github.com/Artleboss2/Glyphi) | 🟡 **Released, still growing** — `desktop-v0.6.0` | ~40,700 lines, installers for 3 systems, CI; some provider sign-ins are written as "not implemented" in the docs |
| [**Veyra**](https://github.com/Artleboss2/Veyra) | 🟠 **Beta** — `Beta-0.21` | Pre-releases only, repo topic says in-development, ARM apps are planned but not supported |
| [**Unslop**](https://github.com/Artleboss2/unslop-cli) | ✅ **Finished** — `v1.2.0` | Release with a Windows installer and a winget manifest (listing in review), 14 slash formulas |
| [**FORT_CORE**](https://github.com/Artleboss2/Fortnite-optimizer) | ✅ **Released** — `v1.2.6` | Installers for Windows and Linux (`.exe`, `.deb`, AppImage), 0 % CPU when idle |
| [**Frython**](https://github.com/Artleboss2/frython) | 🟡 **Source only** | Python with French keywords, transpiled to standard Python; no release yet |
| [**Portfolio**](https://artleboss2.github.io) | ✅ **Live** | Hand-written HTML and CSS, sitemap, case studies |

<details>
<summary><b>Older experiments</b> (finished, small, kept as they are)</summary>

- [**Bloxd Texture Pack**](https://github.com/Artleboss2/Bloxd-Texture-Pack) — textures, skybox and 3D model overrides for Bloxd.io (`CSS`, `WebGL`).
- [**Batch Multitool**](https://github.com/Artleboss2/Batch-Multitool) — Windows automation toolkit (`Batch`).
- [**Game Tracker**](https://github.com/Artleboss2/Game-Tracker) — gaming library tracker (`JavaScript`).
- [**PowerShell Starting Animation**](https://github.com/Artleboss2/Powershell-Starting-Animation) — terminal start animation (`PowerShell`).

</details>

---

## 🛠 Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=cpp,cs,rust,js,html,css,python&theme=dark&perline=7" alt="C++, C#, Rust, JavaScript, HTML, CSS and Python">

</div>

```
Systems      C++20 · Win32 · software rasterizer · arena allocators
Desktop      Rust (ratatui, iced) · C# / .NET Framework · GDI+ · WebView2
Web          HTML5 · CSS3 · vanilla JavaScript · Canvas API · Audio API
Mobile       Android tooling · adb · React Native
Automation   PowerShell · Batch · shell
Measure      memory profiling · frame timing · binary size · SHA-256 verification
```

---

## 📊 GitHub

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Artleboss2&theme=github_dark" width="720" alt="GitHub profile summary of Arthur Godart (Artleboss2)">

<img src="https://github-readme-stats.vercel.app/api?username=Artleboss2&show_icons=true&theme=github_dark&hide_border=true&include_all_commits=true&rank_icon=github" height="165" alt="GitHub statistics for Arthur Godart (Artleboss2)">
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Artleboss2&layout=compact&theme=github_dark&hide_border=true&langs_count=8" height="165" alt="Most used languages by Arthur Godart (Artleboss2)">

</div>

---

## 🤝 Open source contributions

- 🔧 [**horsicq/XTranslation**](https://github.com/horsicq/XTranslation/pull/166) — French localization, PR #166 touches ten files, merged.
- 🌐 [**public-apis/public-apis**](https://github.com/public-apis/public-apis) — additions to the free API collection.
- 🧩 [**UsageAtlas**](https://github.com/Artleboss2/UsageAtlas-Unofficial) — unofficial fork with private provider readers and cloud attribution.

---

## ❓ About Arthur Godart

**Who is Arthur Godart?**
Arthur Godart is a 16-year-old software developer from Montréal, Québec, Canada. He writes game engines, desktop applications and developer tools, and publishes them on GitHub as **artleboss2**.

**What is artleboss2?**
`artleboss2` is the online handle of Arthur Godart. It is used on GitHub (github.com/Artleboss2) and on his portfolio (artleboss2.github.io).

**How old is Arthur Godart?**
He is 16 years old.

**What is his best project?**
ApexCore, a C++20 game engine with a software renderer and no dependency at all, released as v1.0.0 in December 2026.

**Does he speak French?**
Yes. French is his first language; he writes code, documentation and commits in French and English.

**How to contact him?**
By email: [agodart.ca@gmail.com](mailto:agodart.ca@gmail.com), or through [his portfolio](https://artleboss2.github.io).

---

<div align="center">

<sub><b>Arthur Godart</b> · artleboss2 · Montréal, Québec, Canada · © 2026</sub>
<br>
<sub>Profile README written by hand. Last updated 13 December 2026.</sub>

</div>
