<div align="center">

<a href="https://thegit.ai">
  <img src="https://raw.githubusercontent.com/thegitai/.github/main/assets/banner.png" alt="TheGitAI Coding Agent - Next-gen multimodal AI coding agent with native Computer Control and headless background screen on Linux and macOS" width="900">
</a>

<p>
  <a href="https://www.npmjs.com/package/@thegitai/cli"><img src="https://img.shields.io/npm/v/@thegitai/cli?color=3fc7c7&label=%40thegitai%2Fcli&logo=npm&logoColor=white&style=flat-square" alt="npm version"></a>
  <a href="https://thegit.ai/docs/computer-control/overview"><img src="https://img.shields.io/badge/Computer%20Control-Linux%20(Wayland%20%26%20X11)%20%C2%B7%20macOS%20%C2%B7%20Windows-3fc7c7?style=flat-square" alt="Computer Control"></a>
  <a href="https://thegit.ai/docs/computer-control/your-screen-or-the-background"><img src="https://img.shields.io/badge/Headless%20Background%20Screen-Linux%20%26%20macOS-0f766e?style=flat-square" alt="Headless Background Screen"></a>
  <a href="https://chromewebstore.google.com/detail/thegitai/jipbjphlelfilkhdjkfdficafjhgjfmk"><img src="https://img.shields.io/badge/Chrome%20Extension-Signed--In%20Browser-1f2937?style=flat-square&logo=googlechrome&logoColor=white" alt="Chrome Extension"></a>
</p>

**[TheGitAI Coding Agent](https://thegit.ai)** · **[Computer Control Docs](https://thegit.ai/docs/computer-control/overview)** · **[Download](https://thegit.ai/download)** · **[Desktop App](https://thegit.ai/desktop)** · **[Models](https://thegit.ai/models)** · **[Pricing](https://thegit.ai/pricing)** · **[Product Tour](https://thegit.ai/tour)** · **[YouTube](https://www.youtube.com/@thegitai)**

</div>

---

[**TheGitAI Coding Agent**](https://thegit.ai) **is a next-gen multimodal AI coding agent across CLI, desktop app with built-in IDE, and signed-in Chrome - featuring native vision-based Computer Control and an optional headless background screen on Linux (Wayland & X11) and macOS.** It understands complex codebases, ships multi-file features, and operates your real desktop apps and browser from one unified workspace powered by the latest frontier models from leading AI labs - with zero plugin wiring and zero server storage of your code, prompts, or sessions.

## Native Computer Control & Headless Background Screen (Linux & macOS)

What no other coding agent ships natively today:

1. **Headless background screen on Linux & macOS (keep your screen, mouse, and keyboard):** Choose **Allow in the background** and [TheGitAI Coding Agent](https://thegit.ai) launches its own isolated virtual screen on your machine. It opens and operates desktop apps, GUIs, and browsers on its own screen while you keep coding, browsing, or watching a movie on yours. Watch live in a compact preview window, click **Pause** anytime to step in (for example, to sign in), **Resume** when ready, or **Stop** immediately.
2. **Native vision-based Computer Control on Linux (Wayland & X11), macOS, and Windows:** Turns on in under 5 seconds directly on your own machine - no cloud sandboxes, no third-party MCP bridges, and no plugins to stitch together. Because it runs on the machine you already use, your local repos, files, and work stay preserved. Need it right in front of you? Pick **Allow on my screen** and press **Esc** anytime to take back control.
3. **Model-agnostic Computer Control (never locked to one AI lab):** Claude Code only drives your computer with Claude and Codex only with GPT. TheGitAI Coding Agent lets you drive both coding and native desktop computer control with the latest frontier models from OpenAI, Anthropic, Google, xAI, DeepSeek, Moonshot AI, and more - plus `Auto` routing, switching mid-session without losing context.

<div align="center">
<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://thegit.ai/docs/computer-control/your-screen-or-the-background">
        <img src="https://thegit.ai/tour/computer-control.webp" alt="TheGitAI Coding Agent permission prompt: Allow in the background or Allow on my screen" width="420">
      </a><br>
      <sub><b>Choose per turn or per session:</b> run on an isolated background screen or on your active display.</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://youtu.be/2K3klt4DNYc">
        <img src="https://thegit.ai/showcase/computer-freecad.webp" alt="TheGitAI Coding Agent operating FreeCAD natively on a Linux background screen" width="420">
      </a><br>
      <sub><b>Linux headless background screen in action:</b> operating FreeCAD natively while your main desktop stays free.</sub>
    </td>
  </tr>
</table>
</div>

### How TheGitAI Coding Agent Computer Control compares

| Capability | TheGitAI Coding Agent | Typical coding agents |
| --- | --- | --- |
| **Linux Computer Control (Wayland & X11)** | **Native** (turns on in under 5 seconds, zero plugin wiring) | macOS/Windows only, or requires manual third-party MCP servers |
| **Headless Background Screen** | **Built in on Linux & macOS** (isolated screen, Pause / Resume / Stop) | Hijacks your active pointer and keyboard |
| **Models Driving Computer Control** | **Multi-lab frontier models** (OpenAI, Anthropic, Google, xAI, DeepSeek, Moonshot AI + Auto) | Locked to a single lab's models |
| **Local Machine Continuity** | **Runs on your machine** (repos, apps, and state preserved; zero server storage) | Isolated cloud VMs or throwaway containers |

**Enable Computer Control (Linux & macOS):**

```bash
curl -fsSL https://thegit.ai/computer/install | bash
```

**Windows 11 (PowerShell - on-screen control):**

```powershell
curl.exe -fLO https://thegit.ai/computer/TheGitAI-Computer-Setup.exe; .\TheGitAI-Computer-Setup.exe
```

[Linux (Wayland & X11) setup](https://thegit.ai/docs/computer-control/set-up-on-linux) · [macOS setup](https://thegit.ai/docs/computer-control/set-up-on-macos) · [Windows setup](https://thegit.ai/docs/computer-control/set-up-on-windows) · [Watch the Computer Control demo](https://youtu.be/2K3klt4DNYc)

---

## Full multimodal coding agent in one workspace

<div align="center">
  <a href="https://thegit.ai/desktop">
    <img src="https://thegit.ai/tour/desktop-app.webp" alt="TheGitAI Coding Agent desktop app with built-in IDE, chat, file tree, and changes panel" width="840">
  </a>
</div>

| Capability | What you get out of the box |
| --- | --- |
| **CLI + Desktop App with Built-In IDE** | Native desktop window (chat + built-in IDE + git staging and change review) and full terminal CLI across Linux, macOS, and Windows under one account. Works standalone or beside Neovim, JetBrains, VS Code, Zed, or SSH. |
| **Signed-In Chrome Control** | Official [TheGitAI Chrome extension](https://chromewebstore.google.com/detail/thegitai/jipbjphlelfilkhdjkfdficafjhgjfmk) connects directly to the Chrome browser you are already signed into, inside its own tab group, to test and verify real web apps. [Browser Control docs](https://thegit.ai/docs/browser-control/overview) |
| **Unified Frontier Models & Capacity** | One workspace powered by the latest frontier models from leading AI labs with `Auto` routing and `Low`, `Balanced`, or `Deep` reasoning effort - switch mid-session without losing context. Cleanly structured across Free, Plus, and Pro plans with substantially higher frontier model capacity. [Models](https://thegit.ai/models) · [Pricing](https://thegit.ai/pricing) |
| **Undo & Checkpoint Restore** | Conflict-aware undo for any edit, turn, or file, plus checkpoint restore without touching your own changes. |
| **Automatic Local Memory & Zero Server Storage** | Remembers your corrections and preferences between sessions in readable local Markdown files (`AGENTS.md` supported) - no memory files to manage by hand. Zero server storage or logging of code, prompts, or sessions. [Trust & Privacy](https://thegit.ai/docs/safety/trust-and-privacy) |
| **MCP, Skills, Background Jobs & Native Voice** | Local and remote MCP servers, reusable `SKILL.md` agent skills, background jobs, headless scripting (`ai -p` for CI/cron), and native voice dictation in both CLI and desktop. |
| **Fast Feature Delivery** | Need a feature that makes sense for TheGitAI Coding Agent? Submit a [feature request](https://thegit.ai/report) - usually built in a day or two at no charge. |

## Quick start

**Desktop app (macOS & Linux):**

```bash
curl -fsSL https://thegit.ai/desktop/install | bash
```

**Desktop app (Windows PowerShell):**

```powershell
curl.exe -fLO https://thegit.ai/desktop/TheGitAI-Setup.exe; .\TheGitAI-Setup.exe
```

**CLI (Linux, macOS, Windows - Node.js 22+):**

```bash
npm i -g @thegitai/cli
```

```text
ai                          start an interactive session in the current folder
ai "fix the failing tests"  start with an initial request
ai -p "review git diff"     run one headless request in CI, cron, or scripts
```

**Chrome extension:** [Install the TheGitAI Chrome extension](https://chromewebstore.google.com/detail/thegitai/jipbjphlelfilkhdjkfdficafjhgjfmk) · **All installers:** [Download TheGitAI Coding Agent](https://thegit.ai/download)

## Watch it work

- **[Native Computer Control & Background Screen](https://youtu.be/2K3klt4DNYc)** - Driving native desktop apps on Linux and macOS without giving up your screen
- **[Signed-In Chrome Browser Control](https://youtu.be/yFbGC5r9WbY)** - Verifying live web apps inside your own logged-in browser
- **[Desktop App with Built-In IDE](https://youtu.be/hQ-K_VFlMrM)** - Side-by-side chat, built-in editor, and change review
- **[Getting Started with TheGitAI Coding Agent](https://youtu.be/yRRlzwhzquE)** - End-to-end walkthrough of the agent

## Compare & explore

- **Comparisons:** [TheGitAI vs Cursor](https://thegit.ai/vs/cursor) · [TheGitAI vs Cline](https://thegit.ai/vs/cline) · [TheGitAI vs Devin AI](https://thegit.ai/vs/devin)
- **Engineering & Docs:** [Why We Abandoned Repository Indexing](https://thegit.ai/blog/why-we-abandoned-repository-indexing) · [The Prompt Caching Trap in Coding Agents](https://thegit.ai/blog/when-a-shorter-prompt-costs-more) · [TheGitAI Coding Agent Docs](https://thegit.ai/docs) · [AI Manual (`llms-full.txt`)](https://thegit.ai/llms-full.txt)

## Source-visible client

The CLI for [TheGitAI](https://thegit.ai) running on your machine is source-visible in [**`thegitai/thegitai-cli`**](https://github.com/thegitai/thegitai-cli) so you can inspect local file and shell tools, path containment, redaction, approvals, and local session storage directly. Provider access, model routing, and orchestration remain server-side while your code, prompts, and sessions are never stored on our servers.

<div align="center">
<sub><a href="https://thegit.ai">TheGitAI Coding Agent</a> is built by Atlast Technologies · <a href="https://x.com/thegitai">X</a> · <a href="https://www.linkedin.com/company/thegitai">LinkedIn</a> · <a href="https://www.youtube.com/@thegitai">YouTube</a> · <a href="mailto:support@thegit.ai">support@thegit.ai</a></sub>
</div>
