+++
date = '2027-01-01'
title = 'Bluefin, OpenCode, and Hex: Boring Host, Short Brief'
tags = ["linux", "bluefin", "opencode", "hex", "ai", "wayland"]
+++

I'm good at turning “install a compiler” into “fiddle with my Linux setup.” I used to hide the fiddling inside a Debian Distrobox; eventually even the container turned out to be one moving part too many. [Bluefin DX](https://docs.projectbluefin.io/bluefin-dx) stays stock, [mise](https://mise.jdx.dev/) and [OpenCode V2](https://opencode.ai/docs/) live in `$HOME` behind `systemd --user`, Hex stays on the desktop, and OpenCode gets a short `AGENTS.md` plus one default model everywhere.

## 1. Keep the host boring

I run `ghcr.io/ublue-os/bluefin-dx:stable` without layering any `rpm-ostree` packages. Bluefin handles the Wayland desktop, PipeWire, Vulkan, Flatpaks, and atomic updates.

Everything I actually tinker with lives in `$HOME`: `mise` supplies Rust, Go, Node, Python, and `gh`; Linuxbrew fills the remaining gaps (like LLVM); and OpenCode runs as a background `systemd --user` service.

<figure class="bluefin-figure">
  <img src="/images/bluefin-opencode-hex-architecture.svg" alt="Bluefin DX and Hex run on the desktop, OpenCode with mise and headless Firefox run as systemd user services, and everything shares one home directory that is not a sandbox." width="560" height="480">
  <figcaption>One boring host, user services in <code>$HOME</code>. Still not a sandbox.</figcaption>
</figure>

Install `mise` and OpenCode V2 into `$HOME`:

```bash
curl -fsSL https://mise.run | sh
"$HOME/.local/bin/mise" use -g rust go node python gh
curl -fsSL https://opencode.ai/v2/install | bash -s -- --no-modify-path
"$HOME/.opencode/bin/opencode" --version
```

Run the shared OpenCode server as a user service (`~/.config/systemd/user/opencode-service.service`) and put your toolchain directories right in its `PATH`:

```ini
[Unit]
Description=OpenCode background server
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
Environment="PATH=%h/.local/bin:%h/.blood/bin:%h/.opencode/bin:%h/.local/share/mise/shims:/home/linuxbrew/.linuxbrew/opt/llvm/bin:/home/linuxbrew/.linuxbrew/bin:/usr/local/bin:/usr/bin:/bin"
ExecStart=%h/.opencode/bin/opencode serve --service
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=default.target
```

Two small lessons from my own logs:

1. **Bake tool paths into the service `PATH`.** Before I did that, subagents prefixed hundreds of shell commands with `export PATH=...` just to find `clang` or `blood`.
2. **Never let a daily upgrade timer `try-restart` the service.** I had a systemd timer upgrading the CLI and immediately restarting `opencode-service.service`, which sent `SIGTERM` straight into active Code Mode scripts and background shells. Now the timer installs the binary and fires `notify-send`; I run `/restart` inside OpenCode when things are idle so it hands running shells over cleanly.

Enable lingering (`loginctl enable-linger "$USER"`) so user services outlive desktop lock and logout. Everything still shares `$HOME`, so a bad command can still wreck my checkout. This isn't a sandbox.

## 2. Keep the brief short

[OpenCode V2](https://opencode.ai/docs/instructions) reads `~/.config/opencode/AGENTS.md` alongside the project's instructions. I put my habits in the global file and leave build commands in the repo that uses them. The file stays strictly static — no dates, commit SHAs, or generated status — so every session keeps a warm token-0 prompt cache.

<figure class="bluefin-figure">
  <img src="/images/opencode-delegation-flow.svg" alt="Three steps in order: brief and delegate with one writer per worktree and concise reports, exercise the change with tests and automations, commit and hand off after around two compactions. A dashed callout holds pushes to main and pull requests until asked." width="560" height="564" loading="lazy">
  <figcaption>I still have to say yes to a push.</figcaption>
</figure>

The subagent didn't sit through the conversation that got me here. I write down the goal, the scope, what not to touch, and how I'll know it's done. Substantial work that can be finished and checked on its own goes out by default. The main session keeps intent, scope, and tradeoffs, holds the tightly coupled work and anything rolling out to several places at once, and does the final verification. If the follow-up is one small reversible edit, I do it myself; the handoff costs more than the edit. Sometimes writing the brief is when I find out I don't know what I want yet.

Then I want a check that could actually fail. Run the test, try the command, or open the page. Tell me what passed, failed, or didn't run. Make small local commits once the checks pass on that revision.

Checked commits can go to task branches for backup, while pushing to `main`, opening or merging PRs, or posting PR comments still waits until I ask. A push to this blog's `main` publishes it. If I'm going to publish a sentence I regret, I'd like to do it myself.

If I keep catching the same bug, a test has a better shot than another line in `AGENTS.md`. A type or lint rule will do, too. Lauren Tan makes the case in [All Code Is Slop (Except Mine)](https://youtu.be/O_zcc6Xl12g).
<details class="bluefin-details">
<summary>Read the exact 30-line <code>AGENTS.md</code></summary>

```markdown
# Writing

Be terse. Lead with the outcome. When background work or subagents are running, end with a 1-line status and next step.

# Execution

Execute straightforward next steps without asking for confirmation; pause only for destructive actions, shared infra/prod changes, or ambiguous product decisions. Use `automation` instead of `shell` + `sleep` to wait on CI, ArgoCD, or long jobs; prefer CLI/APIs over `browse` when an API exists. Start a fresh session with `/handoff` at major milestones or after ~2 compactions rather than nursing multi-day threads.

# Code

Prefer minimal, surgical changes that net-reduce code and tech debt; avoid bloated abstractions and never use teammate names in tests or fixtures.

# Delegation

Delegate substantial, independently verifiable work by default: `explore` for read-only investigation, `general` for self-contained implementations or benchmarks. The coordinator owns shared rollouts and final verification. Keep writes single-threaded per worktree and reuse workers instead of spawning duplicates. Subagents return concise reports (≤1,500 tokens: status, `file:line`, commands and exit codes) and write verbose logs or diffs to `/tmp/opencode/`.

# Git

Push checked commits to task branches regularly for backup and collaboration. Push to `main`, open or merge PRs, or post PR comments only when asked.

# Browser & UI

- Use Anomaly `browse` (`execute`/`status`/`tabs`, with `unattended-browser`) against the pinned native headless Firefox (`firefox`, `headless-firefox.service`) for corporate logins, Teams/Backstage/ArgoCD/Jenkins, and TOTP; OpenCode's built-in browser stays available for interactive desktop previews and workspace files.
- For standalone UIs and reports in repos with no web stack, load `standalone-ui`.

# Blood

- **Toolchain & CI:** use the latest `blood` and `bandage` releases, let Blood's RAM-aware parallelism and `~/.blood/bin/blood` defaults handle jobs/LLVM/scheduling, separate `build` vs `build-dev` outputs, and cache `~/.cache/blood/v1/pkgs` in CI.
- **Workflow:** iterate with targeted `blood test` (`<file>`, `-k`, `--failed`, `BLOOD_TEST_VM=1` for pure suites, `--slowest`) and `blood build --dev` — never bare workspace `blood check` or release `blood build` in the inner loop; run `blood check`, `blood lint`, `--all-reaching`, and `bandage audit` once at the end.
- **Quality:** model states with enums/linear types, inject fake test layers (`MemFs`, `Clock.Test`, `Env.Test`, `Stdio.Capture`) and `std.r#test.TempDir`, use `pkg/verify` + `@tag("slow")` + `@budget` test wrappers + `blood bench`/`profile`, and enforce boundaries via `bandage.toml` and `blood-lint.json`.
```

</details>

### One model, one config

<figure class="bluefin-figure">
  <img src="/images/opencode-one-model-config.svg" alt="The orchestrator runs build or plan on DeepSeek Flash 1214 at max effort and can flip via /models to a beefier lead, while general and explore subagents stay pinned to DeepSeek Flash 1214 at high and low effort with step caps." width="560" height="512" loading="lazy">
  <figcaption>Pin the workers so you can swap the orchestrator without blowing up the bill.</figcaption>
</figure>

For a while I ran a zoo of providers and flipped models mid-session depending on the mood. Looking at my own SQLite session DB cured me of that: switching models mid-thread busts the prompt cache and triggers giant cold compactions, and routing subagents to 1M-context frontier models quietly became two-thirds of my bill.

Now I default everything to one fast, cheap 1M-context model — currently DeepSeek V4.1 Flash 1214 (`opencode-go/deepseek-v4.1-flash`) — and only vary reasoning effort (`#max` / `#high` / `#low`) and step budgets by agent role. It speaks native parallel tool calling and OpenCode's [Code Mode](https://anoma.ly/notes/codemode/) cleanly, holds ~98% prefix cache hits across long sessions, and lets me swap in whatever wins next quarter with a one-line edit:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "opencode-go/deepseek-v4.1-flash",
  "update": "notify",
  "agents": {
    "build":   { "model": "opencode-go/deepseek-v4.1-flash#max" },
    "plan":    { "model": "opencode-go/deepseek-v4.1-flash#max" },
    "general": { "model": "opencode-go/deepseek-v4.1-flash#high", "steps": 60 },
    "explore": { "model": "opencode-go/deepseek-v4.1-flash#low",  "steps": 30 },
    "title":   { "model": "opencode-go/deepseek-v4.1-flash#low" },
    "summary": { "model": "opencode-go/deepseek-v4.1-flash#low" }
  },
  "compaction": {
    "auto": true,
    "background": true,
    "buffer": "40%",
    "keep": { "tokens": 24000 }
  },
  "websearch": { "provider": "random" },
  "experimental": {
    "full_codemode": true,
    "subagent_depth": 1
  },
  "permissions": [
    { "action": "shell", "resource": "git push * --force*", "effect": "deny" },
    { "action": "shell", "resource": "git push * -f*",      "effect": "deny" },
    { "action": "read",  "resource": "*.env",               "effect": "deny" },
    { "action": "read",  "resource": "*.env.*",             "effect": "deny" },
    { "action": "read",  "resource": "*.env.example",       "effect": "allow" }
  ]
}
```

A few deliberate choices hiding in those 25 lines:

- **`compaction` inherits the session model** so summaries stay cache-warm instead of cold-reading half a million tokens. A percentage `"buffer": "40%"` compacts around ~600k on a 1M window (before context rot sets in) and scales automatically when a future model has a different window.
- **`websearch.provider: "random"`** automatically fails over on HTTP 429s instead of letting parallel subagents hammer one rate-limited provider.
- **`subagent_depth: 1`** plus `steps` caps prevent runaway recursive fan-out.
- **Pinned subagents make upgrading the lead trivial.** Because `general`, `explore`, `title`, and `summary` are pinned explicitly, I can start a hard session with a beefier orchestrator via `/models` (or change just `agents.build.model`) and every spawned worker still stays on DeepSeek Flash 1214.
- **Explicit `deny` rules** are the real safety floor when `cli.json` runs `permissions: "autoaccept"`, because `autoaccept` approves `ask` rules automatically.

### Keep the primary session focused

I send `explore` (`#low`) to trace something read-only, or to review a change without touching it. I want paths and evidence back, not all the `grep` output. `general` (`#high`) owns a self-contained package: find it, change it, verify it, commit it locally. I reuse the same worker for revisions instead of spawning duplicates. Readers can share a stable checkout; writers get separate [git worktrees](https://git-scm.com/docs/git-worktree), one writer per worktree, plus their own ports or databases if they'd otherwise collide.

Three habits that cut my compaction churn more than any plugin:

1. **Cap subagent reports.** Unbounded subagent replies were hitting 60–105 KB and triggering back-to-back parent compactions. Workers now return ≤1,500 tokens (status, `file:line`, commands + exit codes) and spill verbose logs or diffs to `/tmp/opencode/`.
2. **Use OpenCode `automations` for waits.** Polling CI or ArgoCD with `shell` + `sleep` burns turns and context; a zero-token automation watches status and only wakes the session when something finishes or fails.
3. **Retire threads early with `/handoff`.** Multi-day threads that compact twenty times drift anyway. I dropped a 10-line command at `~/.config/opencode/commands/handoff.md` so starting a clean session takes one command:

```markdown
---
description: Write a compact .opencode/handoff.md checkpoint so a fresh session can continue cleanly
---

Write a concise handoff checkpoint to `.opencode/handoff.md` (≤1,200 tokens) covering:
- **Goal & constraints:** non-negotiable requirements and anything not to touch
- **Current state:** verified changes, commits/branches, and what still fails or remains
- **Key decisions:** tradeoffs made and rejected paths so the next session does not retry them
- **Key files:** exact `path:line` pointers (no pasted file dumps)
- **Verify command:** exact smallest command to prove current state
- **Next step:** concrete first action for the next session

If `$ARGUMENTS` is provided, focus the handoff on: $ARGUMENTS
```

### Skills are files

The `Browser & UI` section of `AGENTS.md` points at skills. A skill is just a folder under `~/.config/opencode/skills/` with a `SKILL.md` in it (with `~/.agents/skills/` for cross-agent tool skills and `.opencode/skills/` for repo-local ones). The frontmatter carries a `name` and a `description`, and that pair is all OpenCode puts in front of the model. The body arrives only when the agent calls the `skill` tool with the folder's ID, and explicit-only skills set `metadata.opencode/autoinvoke: false` so manual workflows (like publishing this post, running disk cleanup, or checking weekly updates) stay out of every turn's prompt until I ask for `@skill-id`.

Big reference tables and install scripts sit in `references/` next to `SKILL.md` so they load only when needed instead of padding every session that touches the skill. Mine are mostly global because I want the same habits in every checkout.

`standalone-ui` is short enough to paste whole. I load it when a repo has no front end and I'm about to invent one:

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

The `unattended-browser` skill is longer and mostly mine, so here's the summary instead of the file. I switched from headless Chrome to a dedicated **native headless Firefox** service (`headless-firefox.service`, WebDriver BiDi) driven through Anomaly's `browse` MCP (`execute`/`status`/`tabs`) because it survives GNOME Wayland screen lock with no container or VNC plumbing. OpenCode's built-in desktop browser stays available for interactive previews and workspace files, while unattended logins stay on the pinned `firefox` profile. Credentials never enter the prompt or transcript: a local helper streams username, password, and live TOTP from an age-backed password store straight into `browse execute` on stdin.

A portable version, minus my machine's names:

```markdown
---
name: browser-login
description: Sign in with Anomaly browse against headless Firefox using a local password store, and hand off interactive MFA.
---

1. Confirm the pinned headless `firefox` browser with `status`, then pass its id when opening tabs.
2. Stream credentials and TOTP from the local password store directly into `execute` via stdin so secrets never appear in argv or the transcript.
3. On push MFA, a passkey, or a captcha, stop and ask the person to approve instead of looping.
4. Snapshot after the redirect to verify the signed-in view instead of assuming the click worked.
```

The value isn't the prose. It's that the agent stops asking which browser I meant, stops dying when my screen locks, and stops pasting my password into the transcript.

**Prior art.** I borrowed most of it: [Carson Gross's Grug](https://grugbrain.dev/), [Locality of Behavior](https://htmx.org/essays/locality-of-behaviour/), [Chesterton's fence](https://en.wikipedia.org/wiki/G._K._Chesterton#Chesterton's_fence), [Mitchell Hashimoto](https://mitchellh.com/writing) on small increments, and Casey Muratori's [Semantic Compression](https://caseymuratori.com/blog_0015) on starting with concrete code.

## 3. Keep the audio local

<figure class="bluefin-figure">
  <img src="/images/hex-voice-pipeline.svg" alt="Hex transcribes microphone audio on the device. Hex can paste the transcript into the focused app; only text can go to a remote model if you rewrite or submit it." width="560" height="656" loading="lazy">
  <figcaption>Hex does the listening. A remote model only gets text.</figcaption>
</figure>

Install [Hex](https://anoma.ly/hex) on the **host**, then open it from the app launcher:

```bash
curl -fsSL https://anoma.ly/hex/files/install-linux.sh | sh
```

[Parakeet](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2) runs on my Vulkan iGPU. [Silero VAD](https://github.com/snakers4/silero-vad) detects speech, and I use [Labs](https://github.com/anomalyco/hex/blob/dev/docs/features/labs.md) for spoken formatting and filler-word removal. I bound `F8`; [Hex defaults to `Ctrl+Alt+Space` on GNOME](https://github.com/anomalyco/hex/blob/dev/docs/linux.md#shortcuts).

Hex transcribes on-device. The audio stays here. If I use a remote model to rewrite a dictation or submit it to one in OpenCode, that model gets the transcript.

Dictation makes it easier to write a long prompt. I'm trying not to take that as encouragement.
