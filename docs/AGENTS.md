# Agent Context Document — Wan2GP

> **Purpose:** This document gives any AI agent (or new developer) complete context about this system in one place, so they can contribute meaningfully without needing to hunt through the codebase.  
> **Update this document** at every major milestone, new feature addition, or architectural decision.  
> **Last updated:** March 2026

---

## WinWinLabs Mission — Educate · Innovate · Impact

**WinWinLabs** is the parent brand behind this platform and all its sub-projects. It exists for three reasons, and everything we build must serve all three:

- **Educate** — Every feature, pattern, and decision should make the people who use, build, or observe it *smarter*. Document clearly. Choose approaches that teach. Demos should show real-world value, not toy examples. When there's a simpler path that a junior developer could follow vs. a clever one only experts understand, choose simple.
- **Innovate** — Push beyond what already exists. Don't copy — raise the bar. Ask: *what problem does nobody else solve well?* Build for that. This applies to UX, hardware, data pipelines, and dev process alike.
- **Impact** — Measure what matters. Code that ships but nobody uses has no impact. Prioritize features that reach real people, solve real friction, and create demonstrable change. Mock data is a dev tool, not a destination — real deployment with real users is always the goal.

**Every agent task must be evaluated against this lens.** Before closing a PR, ask: does this educate someone, push something forward, and land in the real world?

---

## Guardrails — Read This Before Touching Anything

1. **NEVER run destructive code or commands without thinking through the impacts.**

2. **Do not over-engineer.** Keep solutions as simple as possible. Add complexity only when there is a demonstrated need. The codebase has a tendency toward complexity — push back against it.

3. **Comment your code.** Every non-obvious function, query, and component should have a comment explaining *why* it exists, not just *what* it does. Future agents and developers depend on this.

4. **One branch per change.** Never commit directly to `main`.

---

## Repository Context — Read Before Every Session

### What This Repo Is
This is **WinWinLabs/Wan2GP**, a fork of [deepbeepmeep/Wan2GP](https://github.com/deepbeepmeep/Wan2GP) — a local AI video/image/audio generation platform with a Gradio web UI. It runs entirely on-device using the GPU. It cannot be hosted on GitHub Pages or standard web servers (requires GPU compute).

### Full Setup & Architecture Reference
See [docs/SETUP_FORK_WORKFLOW.md](SETUP_FORK_WORKFLOW.md) for:
- Complete architecture diagram
- Hardware requirements (minimum and recommended)
- Step-by-step environment setup from scratch
- Git fork/sync workflow
- LTX-2 recommended settings per VRAM tier
- Troubleshooting reference

### Git Remotes
- `origin` → `https://github.com/WinWinLabs/Wan2GP.git` (our fork — push here)
- `upstream` → `https://github.com/deepbeepmeep/Wan2GP.git` (original — pull updates from here)

**To sync from upstream:**
```powershell
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

### Local Environment (Windows)
- **Conda env:** `wan2gp` — Python 3.10.9, PyTorch 2.6.0+cu126
- **Activate before any work:** `conda activate wan2gp`
- **Launch app:** `python wgp.py` → opens at `http://127.0.0.1:7860`
- **Terminal note:** Use the **PowerShell Extension** terminal in VS Code — that is where conda is initialized. The default PowerShell terminal does NOT have conda on PATH.

### Hardware on Development Machine
- GPU: NVIDIA GTX 1660 Ti — **6 GB VRAM**
- This is the minimum supported tier. LTX-2 at 480p requires Memory Profile 4 + Distilled finetune. Not practical for regular generation work — best used for UI/plugin development and testing on short clips only.

### Branch Policy
- Never commit to `main` directly
- Branch naming: `dev/feature-name`
- Current active branch: `setup_v1`

### Key Directories
| Path | Purpose |
|------|---------|
| `wgp.py` | Main entry point — UI and generation orchestration |
| `defaults/*.json` | Model definitions (URLs, params, VRAM profiles) |
| `finetunes/` | Custom model overrides (gitignored user content) |
| `plugins/` | Optional extensions loaded at startup |
| `shared/` | Shared utilities (audio, video, attention, loras) |
| `docs/` | All documentation — update after major changes |
| `models/` | Downloaded model checkpoints (gitignored, large files) |

---

## Milestone Log

*Add a row here each time a major feature is completed or a significant architectural decision is made.*

| Date | Milestone |
|------|-----------|
| March 2026 | Initial fork setup: upstream remote added, conda env created, PyTorch installed, WanGP verified launching on GTX 1660 Ti |
