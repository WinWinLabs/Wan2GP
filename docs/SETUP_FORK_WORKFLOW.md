# WanGP Fork Setup & Workflow Guide

> **Purpose:** Complete reference for setting up this forked repo locally, keeping it synced with upstream, and running WanGP. Written for both human developers and AI agents starting a new session.
> **Last updated:** March 2026

---

## What WanGP Is

WanGP is a **local, GPU-accelerated AI media generation platform** with a Gradio web UI. It is **not** a traditional web app — it runs entirely on the local machine:

1. A Python process launches a local Gradio web server (default port 7860)
2. All AI inference runs locally using the GPU
3. Model checkpoints are auto-downloaded from HuggingFace on first use

**Cannot run on GitHub Pages** (static host, no compute). **Cannot run on most free cloud tiers** (no GPU). Free GPU options for experiments only:
- Google Colab (free T4, 15 GB VRAM, session-limited)
- Kaggle Notebooks (free T4/P100, 30 hr/week)

The tool is designed for local use.

---

## Hardware Requirements

| Component | Minimum | Recommended | Notes |
|-----------|---------|-------------|-------|
| GPU VRAM | 6 GB | 12–16 GB | 6 GB limits to very short 480p clips with Profile 4 |
| System RAM | 16 GB | 32 GB | More RAM = faster model loading via pinning |
| Storage | 20 GB free | 50+ GB | Model checkpoints are 5–22 GB each |
| OS | Windows 10/11 | Windows 11 | Native Windows; no WSL needed |
| GPU | GTX 10XX minimum | RTX 30XX+ | AMD RDNA2+ also supported |

### LTX-2 Specific Requirements
| Resolution | Duration | Minimum VRAM | Profile |
|-----------|----------|-------------|---------|
| 480p | 5s | 6 GB | 4 (slowest) |
| 720p | 10s | 8 GB | 4 |
| 1080p | 10s | 12 GB | 3+ |
| 1080p | 20s | 16 GB | 3 |

> **GTX 1660 Ti (6 GB):** Technically minimum supported hardware. Can generate very short 480p clips using Memory Profile 4 + Distilled finetune only. Not practical for regular use — upgrade GPU before doing real work.

### GPU-Rich Alternative
For machines with 16+ GB VRAM, **[ComfyUI](https://github.com/comfyanonymous/ComfyUI)** is the standard alternative — node-based workflow editor using the same underlying models without the VRAM management layer.

---

## Architecture: How the Pieces Interact

```
┌─────────────────────────────────────────────────────┐
│  Browser (localhost:7860)                           │
│  Gradio UI  ←──── wgp.py (entry point & UI logic)  │
└──────────────────────────┬──────────────────────────┘
                           │
              ┌────────────▼────────────┐
              │   shared/  (utilities)  │
              │   - attention modes     │
              │   - audio/video utils   │
              │   - loras management    │
              └────────────┬────────────┘
                           │
         ┌─────────────────▼──────────────────┐
         │  mmgp  (Memory Management GPU Poor) │
         │  - offload.py: layer-by-layer VRAM  │
         │  - quant_router: int8/fp8/gguf       │
         │  - profile_type: 6 VRAM profiles     │
         └─────────────────┬──────────────────┘
                           │
         ┌─────────────────▼──────────────────┐
         │  Model Backends (per defaults/*.json)│
         │  - LTX-2 (video+audio, 19B/22B)     │
         │  - Wan, HunyuanVideo, Flux, etc.     │
         │  - Auto-download from HuggingFace    │
         └─────────────────┬──────────────────┘
                           │
         ┌─────────────────▼──────────────────┐
         │  plugins/  (optional extensions)    │
         │  - Gallery, Upscaler, CivitAI, etc. │
         └────────────────────────────────────┘
```

**Key files:**
- `wgp.py` — main entry point, all UI tabs and generation logic
- `setup.py` — environment setup helper (conda/venv/uv)
- `defaults/*.json` — one JSON per model defining URLs, parameters, VRAM profiles
- `mmgp/` — the core memory management library (installed as a pip package)
- `plugins/` — pluggable extensions loaded at startup
- `finetunes/` — your own custom model definitions

---

## Git Remotes: Fork Structure

This repo is **WinWinLabs/Wan2GP**, a fork of **deepbeepmeep/Wan2GP**.

```
origin    → https://github.com/WinWinLabs/Wan2GP.git   (your fork — push here)
upstream  → https://github.com/deepbeepmeep/Wan2GP.git  (original — pull updates from here)
```

### Setup upstream remote (one-time)
```powershell
git remote add upstream https://github.com/deepbeepmeep/Wan2GP.git
git remote -v  # verify both remotes appear
```

### Sync updates from the original repo
```powershell
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

### Branch policy — NEVER commit directly to main
```powershell
# Start new work
git checkout -b dev/your-feature-name

# Push your branch
git push origin dev/your-feature-name

# Open a PR to your own main on GitHub
```

---

## Prerequisites (Windows, one-time system installs)

These go on the **system**, not inside the conda environment.

| Tool | Purpose | Required? |
|------|---------|-----------|
| Nvidia Drivers (latest) | GPU communication | **Yes** |
| Miniconda | Python environment manager | **Yes** |
| FFMPEG | Video encoding/decoding | **Yes** — must be on PATH |
| Git | Version control | **Yes** |
| CUDA Toolkit | GPU kernel compilation | **No** — PyTorch bundles its own CUDA runtime |
| Visual Studio Build Tools | Compiling optional extensions | Optional (only needed if building SageAttention/Flash Attention from source) |

> **CUDA Toolkit:** Do NOT install it unless specifically needed for kernel compilation. PyTorch wheels (`+cu126`) include the CUDA runtime. A failed CUDA Toolkit install has no impact on WanGP functionality.

### FFMPEG install
1. Download from: `https://github.com/BtbN/FFmpeg-Builds/releases/download/latest/ffmpeg-n8.0-latest-win64-gpl-8.0.zip`
2. Unzip somewhere permanent (e.g. `C:\ffmpeg\`)
3. Add `C:\ffmpeg\bin` to system PATH: search "Edit the system environment variables" → Environment Variables → System variables → Path → New

---

## Python Environment Setup

### Step 1 — Initialize conda for PowerShell (one-time after Miniconda install)
```powershell
& "$env:USERPROFILE\miniconda3\Scripts\conda.exe" init powershell
# Close and reopen terminal after this
```

### Step 2 — Create the conda environment
```powershell
conda create -n wan2gp python=3.10.9
conda activate wan2gp
```

### Step 3 — Install PyTorch (choose your GPU generation)

**GTX 10XX / 16XX (includes GTX 1660 Ti):**
```powershell
pip install torch==2.6.0+cu126 torchvision==0.21.0+cu126 torchaudio==2.6.0+cu126 --index-url https://download.pytorch.org/whl/cu126
```

**RTX 20XX / QUADRO:**
```powershell
pip install torch==2.6.0+cu126 torchvision==0.21.0+cu126 torchaudio==2.6.0+cu126 --index-url https://download.pytorch.org/whl/cu126
pip install -U "triton-windows<3.3"
pip install sageattention==1.0.6
```

**RTX 30XX:**
```powershell
pip install torch==2.6.0+cu126 torchvision==0.21.0+cu126 torchaudio==2.6.0+cu126 --index-url https://download.pytorch.org/whl/cu126
pip install -U "triton-windows<3.3"
pip install https://github.com/woct0rdho/SageAttention/releases/download/v2.1.1-windows/sageattention-2.1.1+cu126torch2.6.0-cp310-cp310-win_amd64.whl
```

**RTX 40XX / 50XX:**
```powershell
pip install torch==2.7.1 torchvision==0.22.1 torchaudio==2.7.1 --index-url https://download.pytorch.org/whl/cu128
pip install -U "triton-windows<3.4"
pip install https://github.com/woct0rdho/SageAttention/releases/download/v2.2.0-windows/sageattention-2.2.0+cu128torch2.7.1-cp310-cp310-win_amd64.whl
```

### Step 4 — Install remaining dependencies
```powershell
pip install -r requirements.txt
```

### Step 5 — Verify
```powershell
python -c "import torch; print(torch.__version__)"
# Expected: 2.6.0+cu126 (or 2.7.1 for 40/50XX)
```

---

## Running WanGP

### Every session
```powershell
# Always use the terminal where conda was initialized (PowerShell Extension in VS Code)
conda activate wan2gp
cd "C:\Users\17208\Desktop\Wan2GP"
python wgp.py
```

Wait 20–30 seconds for startup, then open: `http://127.0.0.1:7860`

> **Note:** The browser may open automatically before the server is ready, showing "connection refused". Just wait and reload.

---

## LTX-2 Settings for 6 GB VRAM

> These are the minimum viable settings. Expect slow generation and limited clip length.

**Before first generation:**
1. Go to **Configuration → Performance**
2. Set **Memory Profile** to **4**
3. Click **Apply**

**Generation settings:**
| Setting | Value |
|---------|-------|
| Model | LTX-2, version 2.0 19B |
| Finetune | **Distilled** (NOT Dev — Dev will OOM) |
| Resolution | 480p |
| Frames | 49 (≈2 seconds) |
| Steps | 4 |

**Why Distilled, not Dev:**
- Dev = full non-distilled model, requires 12+ GB VRAM
- Distilled = knowledge-distilled version, designed for fast generation in 4 steps, fits in 6 GB at 480p
- Dev NVFP4 = for RTX 50XX only (proprietary quantization format)

**Model checkpoint download:** ~5 GB, happens automatically on first generation attempt. Watch the terminal for progress.

---

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `CUDA error: out of memory` | Wrong finetune or profile | Use Distilled finetune + Memory Profile 4; reduce frames |
| `conda not recognized` | Conda not initialized for PowerShell | Run `conda init powershell`, reopen terminal |
| `127.0.0.1:7860 refused` | Server still starting | Wait 30s, reload page |
| PyTorch installed in wrong env | Ran pip before `conda activate` | `conda activate wan2gp` first, then reinstall torch |
| CUDA Toolkit installer fails | VS Build Tools missing, or not needed | Skip it — not required for WanGP base install |

---

## Current Environment State (as of March 2026)

- **Conda env:** `wan2gp` — Python 3.10.9, PyTorch 2.6.0+cu126
- **Location:** `C:\Users\17208\miniconda3\envs\wan2gp\`
- **Repo branch:** `setup_v1` (dev branch for initial setup work)
- **Git remotes:** `origin` (WinWinLabs fork) + `upstream` (deepbeepmeep original) — both configured
- **Status:** Environment fully installed and verified. WanGP launches successfully. LTX-2 generation requires more VRAM than the GTX 1660 Ti (6 GB) provides for practical use.
- **Next step when hardware upgrades:** Set Memory Profile, select Distilled finetune, generate first test clip
