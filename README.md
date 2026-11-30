<p align="center">
  <a href="https://github.com/DenverCoder1/readme-typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&pause=1200&color=58A6FF&center=true&vCenter=true&random=false&width=620&lines=Hi%2C+I%27m+Eason;Camera+BSP+%26+driver+engineer;I+build+the+tools+I+use+every+day;Shanghai%2C+China" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/GeoffBao"><img src="https://img.shields.io/github/stars/GeoffBao?style=for-the-badge&logo=github&labelColor=161B22&color=F78166" /></a>
  <a href="https://github.com/GeoffBao?tab=followers"><img src="https://img.shields.io/github/followers/GeoffBao?style=for-the-badge&logo=github&labelColor=161B22&color=58A6FF" /></a>
</p>

## About

I'm a camera driver engineer based in Shanghai. Since 2014 I've been working on Android device bring-up, and for most of that time on the camera stack: sensor drivers, V4L2 subdev and media controller plumbing, MIPI CSI-2 links, HAL3 request/result metadata, ISP tuning and 3A calibration. The work I do most is the part between a new sensor arriving on a desk and a phone shipping with it — first power-on, register-level debugging, frame drops, cold-start latency, CTS/VTS failures.

I spent most of my career in the ODM business, which means shipping on other people's schedules. From 2016 to 2025 I worked on camera BSP delivery for phone projects, and for about three years led the camera BSP team (~50 engineers across several sites) while still taking the hard bugs myself. I've brought up cameras on Qualcomm, MediaTek and Intel platforms, and worked with most of the mainstream sensor and algorithm vendors along the way.

Since early 2025 I've been working on AI tooling for engineering teams: agent-based workflows, spec-driven development, local knowledge retrieval, and the unglamorous parts — model access, cost, and data handling. I write the tools I use daily, mostly because I get tired of doing the same thing twice.

I like solutions that are still running six months later. Most of what I know came from fixing things that broke in the field.

## What I work on

<table>
<tr>
<td valign="top" width="50%">

**Camera bring-up**

- Sensor driver bring-up over I2C/SPI/CCI: power sequencing, clock and reset, register tables
- V4L2 subdev and media controller pipelines
- MIPI CSI-2 / D-PHY / C-PHY link and timing problems
- Multi-camera and multi-sensor topologies, including dual and triple camera switching

</td>
<td valign="top" width="50%">

**Image pipeline**

- HAL3 stream configuration, request pipeline, metadata and vendor tags
- ISP pipeline tuning with the tuning vendor's toolchain
- 3A integration and calibration (AE / AWB / AF)
- Algorithm integration at HAL and driver level: HDR, MFNR, EIS, beauty and filters

</td>
</tr>
<tr>
<td valign="top" width="50%">

**Performance and stability**

- Cold start, shot-to-shot and shutter-to-callback latency
- Frame drops: buffer management, queue depth, reprocessing path
- Power, thermal and memory budget tuning for camera use cases
- Long-run stability, crash and kernel panic analysis, CTS / VTS / ITS conformance

</td>
<td valign="top" width="50%">

**AI and developer tooling**

- Agent workflows on top of Claude Code and Cursor; custom skills and MCP servers
- Spec-driven development: specify → plan → implement → verify
- Local-first knowledge bases: Obsidian, Heptabase, retrieval over my own notes
- Small CLI tools and scripts that remove repetitive work

</td>
</tr>
</table>

## Work

- **2025 – now · AI engineering tooling.** Agent workflows and internal tooling for engineering teams. Mostly TypeScript and Python, Electron when it needs a UI.
- **2016 – 2025 · Camera BSP, ODM.** Driver bring-up, algorithm integration and performance tuning for mass-production phone projects. Later led a multi-site camera BSP team.
- **2014 – 2016 · Driver development.** Touch, sensor, NFC and camera porting on Android Intel platforms.

## Open source

A few things I actually use:

- [logseq-excalidraw-db](https://github.com/GeoffBao/logseq-excalidraw-db) — Excalidraw integration for the Logseq DB version, with Chinese font support
- [llm-wipa-personal](https://github.com/GeoffBao/llm-wipa-personal) — a Wikipedia-style local front end for an Obsidian vault: search, graph, canvas, no build step
- [LQRLibyuv](https://github.com/GeoffBao/LQRLibyuv) — libyuv wrapper for camera YUV format conversion
- [CameraDebug](https://github.com/GeoffBao/CameraDebug) — scripts I keep reaching for when debugging camera issues

## Tech stack

<p align="center">
  <img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white" />
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Shell-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white" />
  <br/>
  <img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/Obsidian-7C3AED?style=flat-square&logo=obsidian&logoColor=white" />
  <img src="https://img.shields.io/badge/Claude-CC785C?style=flat-square&logo=anthropic&logoColor=white" />
</p>

## GitHub

<p align="center">
  <img height="180" src="https://github-readme-stats.vercel.app/api?username=GeoffBao&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&include_all_commits=true" />
  &nbsp;&nbsp;&nbsp;
  <img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=GeoffBao&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GeoffBao/GeoffBao/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/GeoffBao/GeoffBao/output/github-contribution-grid-snake.svg" />
    <img alt="github contribution grid snake animation" src="https://raw.githubusercontent.com/GeoffBao/GeoffBao/output/github-contribution-grid-snake.svg" />
  </picture>
</p>

## Elsewhere

<p align="center">
  <a href="https://x.com/Easonbaox"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" height="28" /></a>&nbsp;
  <a href="https://www.xiaohongshu.com/user/profile/5936734e5e87e77e581d286f"><img src="https://img.shields.io/badge/小红书-E1003C?style=for-the-badge&logo=xiaohongshu&logoColor=white" height="28" /></a>&nbsp;
  <a href="https://www.youtube.com/@geoffbao9807"><img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" height="28" /></a>
</p>
