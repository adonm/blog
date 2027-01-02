+++
date = '2027-01-01'
title = 'Bluefin, OpenCode, and Hex: Boring Host, Short Brief'
tags = ["linux", "bluefin", "opencode", "hex", "ai", "wayland"]
+++

I'm good at turning “install a compiler” into “rebuild my Linux setup.” Keeping [Bluefin DX](https://docs.projectbluefin.io/bluefin-dx) stock stops me from breaking the OS. Everything I tinker with lives in `$HOME`: [mise](https://mise.jdx.dev/) for toolchains, [OpenCode V2](https://opencode.ai/docs/) and headless Firefox behind `systemd --user`, [Hex](https://anoma.ly/hex) on the desktop, and one fast default model across the lot.

## 1. Keep the host boring

Bluefin DX (`ghcr.io/ublue-os/bluefin-dx:stable`) handles Wayland, PipeWire, Vulkan, Flatpaks, and atomic updates with zero layered `rpm-ostree` packages. Toolchains (`mise` plus Linuxbrew for LLVM) and OpenCode live in `$HOME`.

<figure class="bluefin-figure">
  <img src="/images/bluefin-opencode-hex-architecture.svg" alt="Stock Bluefin DX desktop with Hex on the left and OpenCode V2 plus headless Firefox as systemd user services on the right, both sharing $HOME which is not a sandbox." width="680" height="432">
  <figcaption>One boring host, user services in <code>$HOME</code>. Still not a sandbox.</figcaption>
</figure>

```bash
curl -fsSL https://mise.run | sh
"$HOME/.local/bin/mise" use -g rust go node python gh
curl -fsSL https://opencode.ai/v2/install | bash -s -- --no-modify-path
loginctl enable-linger "$USER"
```

Run OpenCode as a user service (`~/.config/systemd/user/opencode-service.service`) with every toolchain path baked into `PATH`:

```ini
[Service]
Type=simple
Environment="PATH=%h/.local/bin:%h/.blood/bin:%h/.opencode/bin:%h/.local/share/mise/shims:/home/linuxbrew/.linuxbrew/opt/llvm/bin:/home/linuxbrew/.linuxbrew/bin:/usr/local/bin:/usr/bin:/bin"
ExecStart=%h/.opencode/bin/opencode serve --service
Restart=on-failure
```

Two fixes that immediately paid off in my logs:

- **Bake `PATH` into the service unit** so subagents stop prefixing hundreds of shell commands with `export PATH=...`.
- **Don't restart the service from an upgrade timer.** My daily timer installs the binary and fires `notify-send`; I run `/restart` in OpenCode when idle so active jobs hand off cleanly instead of eating `SIGTERM`.

## 2. Keep the brief short

OpenCode reads `~/.config/opencode/AGENTS.md` alongside repo instructions. Keeping it static — no dates, commit SHAs, or generated state — preserves a warm token-0 prompt cache.

<figure class="bluefin-figure">
  <img src="/images/opencode-delegation-flow.svg" alt="Three-stage workflow: brief and delegate with one writer per worktree and concise reports, exercise with the smallest real test and CI automations, commit locally and hand off after around two compactions. A dashed human gate holds pushing to main, PRs, and deploys until asked." width="680" height="426" loading="lazy">
  <figcaption>Task branches for backup; main and PRs still wait for a yes.</figcaption>
</figure>

The rule is simple: write down the goal, scope, constraints, and a real check that can fail. Keep writes single-threaded per worktree, cap subagent replies at ≤1,500 tokens (spill logs to `/tmp/opencode/`), use OpenCode `automations` instead of `shell` + `sleep` for CI, and start a fresh session with `/handoff` after ~2 compactions rather than nursing a multi-day thread.

If I keep catching the same mistake, a test or lint rule beats another line in `AGENTS.md` (Lauren Tan's [All Code Is Slop (Except Mine)](https://youtu.be/O_zcc6Xl12g)).
<details class="bluefin-details">
<summary>Read the exact 31-line <code>AGENTS.md</code></summary>

```markdown
# Writing

Be terse. Lead with the outcome. When background work or subagents are running, end with a 1-line status and next step.

# Execution

Execute straightforward next steps without asking for confirmation; pause only for destructive actions, shared infra/prod changes, or ambiguous product decisions. Use `automation` instead of `shell` + `sleep` to wait on CI, ArgoCD, or long jobs; prefer CLI/APIs over `browse` when an API exists. Start a fresh session with `/handoff` at major milestones or after ~2 compactions rather than nursing multi-day threads.

# Code

Prefer minimal, surgical changes that net-reduce code and tech debt; avoid bloated abstractions and never use teammate names in tests or fixtures.

# Delegation

Lean heavily on subagents by default — they run on cheap fast models (often 10–100× cheaper than the main session) and keep main context clean. Fan out parallel `explore` subagents aggressively for codebase recon, web research, and prior art to sharpen direction before acting; delegate self-contained implementations, tests/benchmarks, and clean-context reviews to `general`. Keep the main session focused on direction, tradeoffs, tightly coupled or trivial edits, shared rollouts, and final verification. Keep writes single-threaded per worktree, reuse workers instead of spawning duplicates, and require concise subagent reports (≤1,500 tokens: status, `file:line`, commands and exit codes; spill verbose logs/diffs to `/tmp/opencode/`).

# Git

Push checked commits to task branches regularly for backup and collaboration. Push to `main`, open or merge PRs, or post PR comments only when asked.

# Browser & UI

- Use Anomaly `browse` (`execute`/`status`/`tabs`, with `unattended-browser`) against the pinned native headless Firefox (`firefox`, `headless-firefox.service`) for corporate logins, Teams/Backstage/ArgoCD/Jenkins, and TOTP; OpenCode's built-in browser stays available for interactive desktop previews and workspace files.
- For standalone UIs and reports in repos with no web stack, load `standalone-ui`.

# Blood

- **Default & migration:** default to Blood (`https://blood-lang.org/`) for all new work I control (projects, tools, scripts, prototypes, throwaways) and progressively migrate existing owned code toward Blood where impact is low, unless stated otherwise. Leave shared/external projects whose stack I don't control and high-impact established codebases as-is; propose wider rewrites separately.
- **Toolchain & CI:** use the latest `blood` and `bandage` releases, let Blood's RAM-aware parallelism and `~/.blood/bin/blood` defaults handle jobs/LLVM/scheduling, separate `build` vs `build-dev` outputs, and cache `~/.cache/blood/v1/pkgs` in CI.
- **Workflow:** iterate with targeted `blood test` (`<file>`, `-k`, `--failed`, `BLOOD_TEST_VM=1` for pure suites, `--slowest`) and `blood build --dev` — never bare workspace `blood check` or release `blood build` in the inner loop; run `blood check`, `blood lint`, `--all-reaching`, and `bandage audit` once at the end.
- **Quality:** model states with enums/linear types, inject fake test layers (`MemFs`, `Clock.Test`, `Env.Test`, `Stdio.Capture`) and `std.r#test.TempDir`, use `pkg/verify` + `@tag("slow")` + `@budget` test wrappers + `blood bench`/`profile`, and enforce boundaries via `bandage.toml` and `blood-lint.json`.
```

</details>

### One model, pinned workers

My own session database cured me of multi-model routing Tetris: switching models mid-thread busts the prompt cache, and unpinned subagents on frontier models quietly ate two-thirds of my bill.

<figure class="bluefin-figure">
  <img src="/images/opencode-one-model-config.svg" alt="Orchestrator build and plan default to DeepSeek V4.1 Flash 1214 at max effort and can flip dynamically via /models to a beefier lead, while general (#high), explore (#low), and title/summary (#low) stay pinned to Flash 1214." width="680" height="448" loading="lazy">
  <figcaption>Pin the workers so flipping the lead model stays cheap.</figcaption>
</figure>

Everything now defaults to **DeepSeek V4.1 Flash 1214** (`opencode-go/deepseek-v4.1-flash`) with reasoning effort tuned per role. It speaks native parallel tools and [Code Mode](https://anoma.ly/notes/codemode/), holds ~98% cache hits, and swaps cleanly in one edit when something better lands:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "opencode-go/deepseek-v4.1-flash",
  "update": "notify",
  "agents": {
    "build":   { "model": "opencode-go/deepseek-v4.1-flash#max" },
    "plan":    { "model": "opencode-go/deepseek-v4.1-flash#max" },
    "general": { "model": "opencode-go/deepseek-v4.1-flash#high" },
    "explore": { "model": "opencode-go/deepseek-v4.1-flash#low" },
    "title":   { "model": "opencode-go/deepseek-v4.1-flash#low" },
    "summary": { "model": "opencode-go/deepseek-v4.1-flash#low" }
  },
  "compaction": { "auto": true, "background": true, "buffer": "40%", "keep": { "tokens": 24000 } },
  "websearch": { "provider": "opencode" },
  "experimental": { "full_codemode": true, "subagent_depth": 1 },
  "permissions": [
    { "action": "read",  "resource": "*.env",               "effect": "deny" },
    { "action": "read",  "resource": "*.env.*",             "effect": "deny" },
    { "action": "read",  "resource": "*.env.example",       "effect": "allow" }
  ]
}
```

- **Flip the lead anytime:** switching a session via `/models` (before turn 1 for a clean cache) upgrades the orchestrator and its `compaction` while every pinned subagent stays on Flash 1214.
- **`buffer: "40%"`** compacts around ~600k on 1M before context rot sets in and scales automatically to future windows.
- **`websearch.provider: "opencode"`** uses hosted [OpenCode Web Search](https://opencode.ai/docs/console/websearch/) ($0.01/search against Console workspace credits instead of racing keyless HTTP 429 limits); explicit `read` **`deny`** rules keep `.env` secrets out even under `autoaccept` (skipping `shell` deny rules avoids OpenCode's strict scanner rejecting compound bash commands).
- **`/handoff`** (`~/.config/opencode/commands/handoff.md`) writes a ≤1,200-token `.opencode/handoff.md` (goal, constraints, state, `path:line` refs, verify command, next step) so retiring a long thread takes one command.

### Skills stay out of the way

Skills live under `~/.config/opencode/skills/<id>/SKILL.md` (plus `~/.agents/skills/` and `.opencode/skills/`). Only `name` and `description` enter the default prompt; manual workflows set `metadata.opencode/autoinvoke: false` so they stay hidden until I type `@skill-id`, and bulky reference tables sit in `references/` on demand.

`standalone-ui` is small enough to paste whole:

```markdown
---
name: standalone-ui
description: Defaults for new standalone UIs, dashboards, and reports built where the repo has no web stack. Load before choosing markup, styling, or CDN assets.
---

# Standalone UI defaults

Use these when adding a UI or report to a repo that has no established front-end stack. When the repo already has a stack, follow the repo.

- No build step: semantic HTML first. Prefer real headings, landmarks, form controls, tables, and labels over divs and ARIA patches.
- Style with [Oat](https://oat.ink) (`@knadh/oat`).
- Icons and simple diagrams: accessible inline SVG with `role="img"` and a title, or `aria-hidden="true"` when decorative.
- CDN assets pinned to an exact version with Subresource Integrity, plus `crossorigin` where required.
- Offline or air-gapped runtime: vendor the same pinned assets locally instead of linking a CDN.

Verify that the page opens standalone, headings form a meaningful hierarchy, controls work by keyboard, and assets load.
```

For unattended logins, `headless-firefox.service` runs native headless Firefox over WebDriver BiDi — it survives GNOME Wayland screen lock without container or VNC plumbing — driven via Anomaly's `browse` MCP while OpenCode's desktop browser handles local previews. Credentials stream from an age-backed password store into `browse execute` on stdin so secrets never hit the transcript. A portable version:

```markdown
---
name: browser-login
description: Sign in with Anomaly browse against headless Firefox using a local password store, and hand off interactive MFA.
---

1. Confirm the pinned headless `firefox` browser with `status`, then pass its id when opening tabs.
2. Stream credentials and TOTP from the local password store directly into `execute` via stdin so secrets stay out of argv and the transcript.
3. On push MFA, a passkey, or a captcha, stop and ask the person to finish instead of looping.
4. Snapshot after the redirect to verify the signed-in view instead of assuming the click worked.
```

**Prior art:** [Grug](https://grugbrain.dev/), [Locality of Behavior](https://htmx.org/essays/locality-of-behaviour/), [Chesterton's fence](https://en.wikipedia.org/wiki/G._K._Chesterton#Chesterton's_fence), [Mitchell Hashimoto](https://mitchellh.com/writing), and Casey Muratori's [Semantic Compression](https://caseymuratori.com/blog_0015).

## 3. Keep the audio local

<figure class="bluefin-figure">
  <img src="/images/hex-voice-pipeline.svg" alt="Local voice pipeline inside an on-device boundary: microphone on F8 feeds Hex running Parakeet and Silero VAD, pasting plain text into the focused app. Crossing the dashed boundary to an optional remote model sends text only, never audio." width="680" height="374" loading="lazy">
  <figcaption>Hex transcribes locally; remote models only ever see text.</figcaption>
</figure>

```bash
curl -fsSL https://anoma.ly/hex/files/install-linux.sh | sh
```

[Hex](https://anoma.ly/hex) runs [Parakeet](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2) on my Vulkan iGPU with [Silero VAD](https://github.com/snakers4/silero-vad) and [Labs](https://github.com/anomalyco/hex/blob/dev/docs/features/labs.md) cleanup, bound to `F8` (default `Ctrl+Alt+Space` on GNOME). Audio stays on the machine; only text leaves if I paste or submit it to a remote model.

Dictation makes it easier to ramble into a prompt. I'm trying not to take that as encouragement.
