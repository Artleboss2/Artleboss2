<div align="center">

<sub><b>ARTLEBOS2</b> &nbsp;·&nbsp; MONTRÉAL, CANADA</sub>

<pre>
█████╗  ██████╗  ████████╗ ██╗  ██╗ ██╗   ██╗ ██████╗
██╔══██╗ ██╔══██╗ ╚══██╔══╝ ██║  ██║ ██║   ██║ ██╔══██╗
███████║ ██████╔╝    ██║    ███████║ ██║   ██║ ██████╔╝
██╔══██║ ██╔══██╗    ██║    ██╔══██║ ██║   ██║ ██╔══██╗
██║  ██║ ██║  ██║    ██║    ██║  ██║ ╚██████╔╝ ██║  ██║
╚═╝  ╚═╝ ╚═╝  ╚═╝    ╚═╝    ╚═╝  ╚═╝  ╚═════╝  ╚═╝  ╚═╝

  ██████╗   ██████╗  ██████╗   █████╗  ██████╗  ████████╗
 ██╔════╝  ██╔═══██╗ ██╔══██╗ ██╔══██╗ ██╔══██╗ ╚══██╔══╝
██║  ███╗ ██║   ██║ ██║  ██║ ███████║ ██████╔╝    ██║
██║   ██║ ██║   ██║ ██║  ██║ ██╔══██║ ██╔══██╗    ██║
╚██████╔╝ ╚██████╔╝ ██████╔╝ ██║  ██║ ██║  ██║    ██║
 ╚═════╝   ╚═════╝  ╚═════╝  ╚═╝  ╚═╝ ╚═╝  ╚═╝    ╚═╝
</pre>

# Arthur Godart

**16-year-old developer. I write video game engines and desktop tools from scratch, for computers that other software left behind.**

<img src="https://img.shields.io/badge/Age-16-444444?style=flat-square" alt="Arthur Godart is 16 years old" height="20">
<img src="https://img.shields.io/badge/Location-Montr%C3%A9al%2C%20Canada-444444?style=flat-square" alt="Arthur Godart lives in Montréal, Canada" height="20">

[![Portfolio](https://img.shields.io/badge/Portfolio-artleboss2.github.io-000000?style=flat-square&logo=googlechrome&logoColor=white)](https://artleboss2.github.io)
[![Email](https://img.shields.io/badge/Email-agodart.ca%40gmail.com-000000?style=flat-square&logo=gmail&logoColor=white)](mailto:agodart.ca@gmail.com)
[![Repositories](https://img.shields.io/badge/Repositories-Artleboss2-000000?style=flat-square&logo=github&logoColor=white)](https://github.com/Artleboss2?tab=repositories)

</div>

---

```bash
$ whoami
> Arthur Godart, 16 years old, Montréal, Canada.
> Known on GitHub as artleboss2.
> I build lightweight desktop software: one C++ game engine, one Android controller,
> one AI usage dashboard, and smaller tools around them.
> Rule I never break: measure it, then write the number in the README.
```

I am **Arthur Godart** (`artleboss2`), a 16-year-old developer from **Montréal, Québec, Canada**.
I write software for modest machines — an 8 GB ThinkPad X250 with old graphics drivers is my test bench.
Most of my projects start with one constraint: memory, or a driver that refuses to run the thing.

---

## 🏆 Best projects

Three projects carry the rest. Each one says what it is, and where it stands.

| # | Project | What it is | Stack | Status |
|:-:|---------|------------|-------|--------|
| 01 | [**ApexCore**](https://github.com/Artleboss2/ApexCore) | A game engine and software renderer with **zero dependency** — no OpenGL, no GLFW, no shader. Three complete games, a scene editor, a 3.2 MB executable. | `C++20` `Win32` `CPU rasterizer` | ✅ **Finished — v1.0.0** (13 Dec 2026) |
| 02 | [**Glyphi**](https://github.com/Artleboss2/Glyphi) | Desktop dashboard for AI coding usage: reads the local logs of your coding agents, shows tokens, limits and cost. Local-first, no account, dashboards in 5 languages. | `Rust` `WebView2` `SQLite` | 🟡 **Released — v0.6.0**, still growing (some provider sign-ins are not built yet) |
| 03 | [**Veyra**](https://github.com/Artleboss2/Veyra) | Android 9 on Windows from a **165 KB** C# shell: APK auditor plus a QEMU Android-x86 machine, driven over adb. No cloud, no account, no WebView. | `C#` `.NET 4.8` `GDI+` `QEMU` | 🟠 **Beta 0.21** — in development (ARM apps planned, not supported yet) |

<sub>Status is from the code and the releases, not from the goals: ApexCore has a stable `v1.0.0` release, Glyphi has `desktop-v0.6.0`, Veyra is on pre-releases only.</sub>

### What each one measures

- **ApexCore** — 9,900 lines of C++, one static library, a 4 MiB arena allocated once, no allocation per frame, fixed 60 Hz step, 150 answered questions in the FAQ.
- **Glyphi** — 40,000 lines, reads Claude Code, Codex, Roo Code and Cline sessions, catalog of 300+ AI coding tools, heatmap, streaks and alerts.
- **Veyra** — 9,000 lines of C#, ~52 MB of working set while the guest Android machine runs in the background.

---

## 📦 Also shipped

| Project | What it is | Stack | Status |
|---------|------------|-------|--------|
| [**Unslop**](https://github.com/Artleboss2/unslop-cli) | Terminal prompt compiler: a vague idea becomes a full spec for a coding agent. 14 slash formulas, NVIDIA NIM, offline fallback. | `Rust` `ratatui` | ✅ **Finished — v1.2.0**, winget listing in review |
| [**FORT_CORE**](https://github.com/Artleboss2/Fortnite-optimizer) | Fortnite command post for Windows and Linux: tracker, shop, Epic service status, `GameUserSettings.ini` editor and a training centre, in a monochrome UI that stays at 0 % CPU when idle. | `Rust` `iced` `SQLite` | ✅ **Released — v1.2.6** (Windows, Linux, `.deb`, AppImage) |
| [**Frython**](https://github.com/Artleboss2/frython) | Python with French keywords, transpiled to standard Python. Serious in execution, not in intention. | `Python` | 🟡 Source only, no release |
| [**Portfolio**](https://artleboss2.github.io) | My site: case studies, notes, project pages. Hand-written HTML and CSS. | `HTML` `CSS` | ✅ **Live** |

<details>
<summary><b>Older experiments</b> (finished, small, kept as they are)</summary>

- [**Bloxd Texture Pack**](https://github.com/Artleboss2/Bloxd-Texture-Pack) — custom textures, skybox and 3D model overrides for Bloxd.io (`CSS`, `WebGL`).
- [**Batch Multitool**](https://github.com/Artleboss2/Batch-Multitool) — Windows automation toolkit (`Batch`).
- [**Game Tracker**](https://github.com/Artleboss2/Game-Tracker) — gaming library tracker (`JavaScript`).
- [**PowerShell Starting Animation**](https://github.com/Artleboss2/Powershell-Starting-Animation) — terminal start animation (`PowerShell`).

</details>

---

## 🛠 Tech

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

<img src="https://github-readme-stats.vercel.app/api?username=Artleboss2&show_icons=true&theme=github_dark&hide_border=true&include_all_commits=true&rank_icon=github" alt="GitHub statistics for Arthur Godart (Artleboss2)" height="165">
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Artleboss2&layout=compact&theme=github_dark&hide_border=true&langs_count=8" alt="Most used languages by Arthur Godart (Artleboss2)" height="165">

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

<sub>Arthur Godart · artleboss2 · Montréal, Québec, Canada · © 2026</sub>
<br>
<sub>Profile README written by hand. Last updated 13 December 2026.</sub>

</div>
