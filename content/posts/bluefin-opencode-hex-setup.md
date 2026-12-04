+++
date = '2026-11-07'
title = 'Bluefin, OpenCode, and Hex: One Container, One Brief'
tags = ["linux", "bluefin", "opencode", "hex", "ai", "wayland"]
+++

I'm good at turning “install a compiler” into “fiddle with my Linux setup.” I do the fiddling in one Debian container now and leave [Bluefin DX](https://docs.projectbluefin.io/bluefin-dx) stock. Hex stays on the desktop. OpenCode gets a 44-line `AGENTS.md`, which is short for me.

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

The subagent didn't sit through the conversation that got me here. I write down the goal, the scope, what not to touch, and how I'll know it's done. The main session owns intent and does the final verification. If the follow-up is one small edit, I do it myself; the handoff costs more than the edit. Sometimes writing the brief is when I find out I don't know what I want yet.

Then I want a check that could actually fail. Run the test, try the command, or open the page. Tell me what passed, failed, or didn't run. Make small local commits once the checks pass on that revision.

No pushing, opening or merging PRs, or deploying until I ask. A push to this blog's `main` publishes it. If I'm going to publish a sentence I regret, I'd like to do it myself. When I do ask, the PR leads with what it touches, where to start reading, and what ran.

If I keep catching the same bug, a test has a better shot than line 45 of `AGENTS.md`. A type or lint rule will do, too. Lauren Tan makes the case in [All Code Is Slop (Except Mine)](https://youtu.be/O_zcc6Xl12g).

<details class="bluefin-details">
<summary>Read the exact 44-line <code>AGENTS.md</code></summary>

```markdown
# Writing

- Report outcome and evidence: what changed, what was observed, what is still unknown.
- Keep observed behavior distinct from intended or target behavior.
- Be terse; cut filler, hedging, and meta-commentary.

# Tools

- Use `execute` and the Code Mode catalog for built-in file and shell operations; brief workers to do the same. If a direct tool is unavailable, check the catalog before treating it as a permission denial.

# Delegation

The coordinator owns intent, scope, and tradeoffs, and does the final verification. It handles small reversible work directly when a handoff costs more than the work.

- `explore` — bounded read-only investigation; returns paths, evidence, and unknowns.
- `general` — a bounded end-to-end unit: discovery, implementation, checks, and a local checked commit when appropriate, with no duplicate `explore` pass.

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

I send `explore` to look things up and get paths and evidence back, not all the `grep` output. `general` gets a bounded unit: find it, change it, check it, commit it locally. Both are told to use `execute` and its Code Mode catalog for file and shell work. I reuse the same worker for revisions. Readers can share a stable checkout; writers get separate [git worktrees](https://git-scm.com/docs/git-worktree), plus their own ports or databases if they'd otherwise collide.

A few lines are just pointers: load the `standalone-ui` skill for a new report, use Anomaly's `browse_*` tools for the browser, and `unattended-browser` for logins and TOTP. No embedded browser.

### Pick a cheaper model for subagents

I don't need my priciest model to find a file. Here's how to give the subagents a cheaper one in the global `opencode.jsonc`. Pick a model and variant you see in `/models`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "agents": {
    "general": {
      "model": "opencode-go/deepseek-v4.1-flash#high"
    },
    "explore": {
      "model": "opencode-go/deepseek-v4.1-flash#low"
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
