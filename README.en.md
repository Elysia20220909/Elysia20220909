<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header.svg" width="100%" alt="Elysia. Curiosity, made useful.">
</picture>

[日本語](./README.md) / English · [𝕏 @Elysia20210806](https://x.com/Elysia20210806)

I'm Elysia (Chloe).<br>
**I'm building an operating system in Rust.**

I also build apps for games I love. For Destiny 2, I made a web app to compare gear and an iPhone app to find weapons by perk.

## What I'm building

### ElysiaAI

When an AI proposes an action, how should the OS decide whether to allow it? I'm building that permission system in Rust. The kernel boots via UEFI. I use QEMU to test memory management and verify access permissions.

`Rust` `UEFI` `QEMU` · Private

### [Liminwall](https://github.com/Elysia20220909/liminwall) (formerly Kurogaki)

Liminwall is a defensive security tool with a Japanese interface. You can investigate incidents using logs. AegisLoop shows how a rule change affects missed detections and false alarms. ICE offers five levels of containment.

`Go` `Next.js` `PostgreSQL` · Public · AGPL-3.0

## Public tools

- **[PC Black Box](https://github.com/Elysia20220909/PC-Black-Box)** — A Windows tool built with C# and .NET. It checks a file's signature, origin, and actual format locally without running or uploading it. I'm preparing to rename it StillLens.
- **[Kryptos K4 Lab](https://github.com/Elysia20220909/kryptos-k4-lab)** — A reproducible, offline toolkit using only the Python standard library to test candidate keys against Kryptos K4 under consistent conditions.

## Games and image generation

I wrote a Lua mod for Cyberpunk 2077 that lets me preview custom items in the game. I also use Python to build image generation workflows in ComfyUI.

<details>
<summary>How I build and test my apps</summary>

- **Web** — I built the Destiny 2 gear comparison screen with TypeScript and SCSS, connected it to the Bungie API in JavaScript, and tested the interface with Playwright.
- **iPhone** — I used Swift and SwiftUI to let players search for weapons by name or perk and sort them by rating.
- **Development environment** — I use PowerShell to sync settings between Codex and Claude Code, with Pester and GitHub Actions to test recovery after an interrupted sync. On WSL, I use shell scripts (`sh`) to check non-root permissions and outbound network restrictions.

</details>

## What I'm exploring

I'm interested in local AI and clear Japanese writing. I've been testing my own forks of these projects. Each link points to the original repository.

- [Strata](https://github.com/Niko1221/Strata) — Run local AI on everyday hardware.
- [PS5LM-Plus](https://github.com/abhi245y/PS5LM-Plus) — Run language models on a PS5.
- [yomiyasu](https://github.com/nanaism/yomiyasu) — Make AI-generated Japanese sound more natural and easier to read.
- [t3code](https://github.com/pingdotgg/t3code) — Use Claude Code and Codex from a computer or phone.
