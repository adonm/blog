+++
date = '2026-11-07'
title = 'Bluefin, OpenCode, and Hex: One Container, One Brief'
tags = ["linux", "bluefin", "opencode", "hex", "ai", "wayland"]
+++

I'm good at turning “install a compiler” into “fiddle with my Linux setup.” I do the fiddling in one Debian container now and leave [Bluefin DX](https://docs.projectbluefin.io/bluefin-dx) stock. Hex stays on the desktop. OpenCode gets a 46-line `AGENTS.md`, which is short for me.

## 1. Keep the host boring

I run `ghcr.io/ublue-os/bluefin-dx:stable` without layering any `rpm-ostree` packages. Bluefin handles the Wayland desktop, PipeWire, Vulkan, Flatpaks, and atomic updates.

I called my [Distrobox](https://distrobox.it/) `dev`. It's Debian 13 on rootless [Podman](https://podman.io/). [OpenCode](https://opencode.ai/) runs there, and [mise](https://mise.jdx.dev/) supplies Rust, Go, Node, Python, and `gh`.

<figure class="bluefin-figure">
  <img src="/images/bluefin-opencode-hex-architecture.svg" alt="Bluefin DX and Hex run on the host, Debian dev runs OpenCode and mise toolchains, and both environments connect to one shared home directory that is not a sandbox." width="560" height="480">
  <figcaption>The host and container share a home directory. Either can change those files.</figcaption>
</figure>

Create `dev` on the host, then enter it:

```bash
distrobox create --name dev --image docker.io/library/debian:13 --yes
distrobox enter dev
```

Install the toolchain and [OpenCode V2](https://opencode.ai/docs/) inside `dev`. I use full paths so I can leave `.bashrc` alone:

```bash
sudo apt-get update && sudo apt-get install -y ca-certificates curl git
curl -fsSL https://mise.run | sh
"$HOME/.local/bin/mise" use -g rust go node python gh
curl -fsSL https://opencode.ai/v2/install | bash -s -- --no-modify-path
"$HOME/.local/bin/mise" exec -- "$HOME/.opencode/bin/opencode" --version
```

Drop `--version` to launch. On the host, I use this Bash function to start OpenCode in `dev`:

```bash
opencode() {
  distrobox enter dev -- "$HOME/.local/bin/mise" exec -- \
    "$HOME/.opencode/bin/opencode" "$@"
}
```

`mise exec` puts the tools on `PATH` in `dev`. I don't need `mise activate` on the host. If an OpenCode service is already running there, I [pass `--standalone`](https://opencode.ai/docs/cli#background-service) to start a private server in `dev`.

Distrobox shares `$HOME`. I can use the same checkout from either shell. I can wreck it from either shell, too. This isn't a sandbox.

## 2. Keep the brief short

[OpenCode V2](https://opencode.ai/docs/instructions) reads `~/.config/opencode/AGENTS.md` alongside the project's instructions. I put my habits in the global file and leave build commands in the repo that uses them.

<figure class="bluefin-figure">
  <img src="/images/opencode-delegation-flow.svg" alt="Three steps in order: brief and delegate, exercise the change, commit locally. A separate dashed callout holds publishing back until someone asks." width="560" height="544" loading="lazy">
  <figcaption>I still have to say yes to a push.</figcaption>
</figure>

The subagent didn't sit through the conversation that got me here. I write down the goal, the scope, what not to touch, and how I'll know it's done. Substantial work that can be finished and checked on its own goes out by default. The main session keeps intent, scope, and tradeoffs, holds the tightly coupled work and anything rolling out to several places at once, and does the final verification. If the follow-up is one small reversible edit, I do it myself; the handoff costs more than the edit. Sometimes writing the brief is when I find out I don't know what I want yet.

Then I want a check that could actually fail. Run the test, try the command, or open the page. Tell me what passed, failed, or didn't run. Make small local commits once the checks pass on that revision.

No pushing, opening or merging PRs, or deploying until I ask. A push to this blog's `main` publishes it. If I'm going to publish a sentence I regret, I'd like to do it myself. When I do ask, the PR leads with what it touches, where to start reading, and what ran.

If I keep catching the same bug, a test has a better shot than line 47 of `AGENTS.md`. A type or lint rule will do, too. Lauren Tan makes the case in [All Code Is Slop (Except Mine)](https://youtu.be/O_zcc6Xl12g).

<details class="bluefin-details">
<summary>Read the exact 46-line <code>AGENTS.md</code></summary>

```markdown
# Writing

- Report outcome and evidence: what changed, what was observed, what is still unknown.
- Keep observed behavior distinct from intended or target behavior.
- Be terse; cut filler, hedging, and meta-commentary.

# Tools

- Use `execute` and the Code Mode catalog for built-in file and shell operations; brief workers to do the same. If a direct tool is unavailable, check the catalog before treating it as a permission denial.

# Delegation

Delegate bounded pieces of substantial work to subagents by default when they can be completed and checked independently.

- `explore` — read-only tracing or independent review; returns paths, evidence, and unknowns.
- `general` — a self-contained work package, such as an implementation or benchmark, from discovery through verification and a checked local commit when appropriate. Skip a separate `explore` pass if it would duplicate discovery.

The coordinator owns intent, scope, tradeoffs, and final verification. Keep tightly coupled work and shared rollouts with the coordinator. Handle small reversible work directly when a handoff costs more than the work.

Briefs state goal, scope, constraints, and definition of done. Reports give outcome, files, checks run, and blockers.

- Yield the turn when the next step depends on worker results; continue useful independent work while it runs.
- Reuse the same worker session for substantial revisions; keep small follow-ups with the coordinator so two writers never compete on one checkout.
- Concurrent writers get separate worktrees and isolated ports and databases.

# Verification & Git

- Exercise changed behavior with the smallest real check; prefer integration or regression coverage over brittle unit tests, and reach for types, lint rules, or tests where they can hold a rule.
- Commit implementation edits locally in small, checked, review-order commits (`<ticket>: <imperative summary>` when known; *why* and constraints in body).
- Push, open or merge PRs, deploy, delete, squash, or rewrite history only when explicitly asked, and only once the relevant checks pass for that same revision.
- PRs lead with blast radius, review order, and the checks that ran.

# Code

- Keep it simple and local: plain data and functions, explicit control flow, concrete code first. Extract only after repetition.
- Respect existing behavior and Chesterton's fence before changing or deleting, and don't copy repo tech debt or hacks into new code.
- Fix root causes rather than patching with timers, retries, casts, or suppressions. Comment non-obvious invariants and external constraints, never a workaround.
- Measure before optimizing; avoid needless allocation and indirection.

# UI & Reports

- New standalone UIs and reports in a repo with no stack: load the `standalone-ui` skill.

# Browser & Web

- Use Anomaly `browse_*` for web and browser work, and the `unattended-browser` skill for logins and TOTP. Do not use the embedded browser.
```

</details>

### Keep the primary session focused

I send `explore` to trace something read-only, or to review a change without touching it. I want paths and evidence back, not all the `grep` output. `general` owns a self-contained package: find it, change it, verify it, commit it locally. Both are told to use `execute` and its Code Mode catalog for file and shell work. I reuse the same worker for revisions. Readers can share a stable checkout; writers get separate [git worktrees](https://git-scm.com/docs/git-worktree), plus their own ports or databases if they'd otherwise collide.

### Skills are files

The last two sections of that file point at skills, and a skill is just a folder under `~/.config/opencode/skills/` with a `SKILL.md` in it. The frontmatter carries a `name` and a `description`, and that pair is all OpenCode puts in front of the model. The body arrives only when the agent calls the `skill` tool with the folder's ID. Scripts and references sit next to it and get read only if the skill says to. A repo can keep its own under `.opencode/skills/`. Mine are global because I want the same habits in every checkout.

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

The `unattended-browser` skill is longer and mostly mine, so here's the summary instead of the file. Anomaly's `browse_*` tools drive a real Chrome; the skill adds the parts I keep forgetting: which browser to target, keeping a session alive when the screen locks, and stopping for a human when a login wants a push approval, a passkey, or a captcha. Credentials stay out of the prompt: it reads a password from a local store and passes it straight to the form fill. No embedded browser, which also means no second browser to log into.

A portable version, minus my machine's names:

```markdown
---
name: browser-login
description: Sign in with the Anomaly browse tools, using a local password store, and hand off push MFA.
---

1. Confirm the browser with `browse_status`, then pass its id to `browse_navigate`.
2. Read the username and password in one step and pass them to `browse_fill`.
3. On push MFA, a passkey, or a captcha, call `browse_handoff` with the tab and let the person finish.
4. Snapshot after the redirect instead of assuming the click worked.
```

The value isn't the prose. It's that the agent stops asking which browser I meant, and stops pasting my password into the transcript.

### Pick a cheaper model for subagents

I don't need my priciest model to find a file. Here's how to give the subagents a cheaper one in the global `opencode.jsonc`. Pick a model and variant you see in `/models`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "agents": {
    "general": {
      "model": "opencode-go/deepseek-v4.1-flash#max"
    },
    "explore": {
      "model": "opencode-go/deepseek-v4.1-flash#high"
    }
  }
}
```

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
