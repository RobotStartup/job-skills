---
name: autoresearch
description: "Use this skill when setting up, running, or analyzing Karpathy's autoresearch autonomous ML experimentation framework. Trigger when the user mentions autoresearch, autonomous ML experiments, automated GPU training, train.py experimentation loop, validation BPB, bits-per-byte optimization, climbmix dataset, overnight ML runs, or any workflow involving an AI agent autonomously modifying and evaluating model training code in a loop. Also trigger when the user wants to monitor experiment progress, analyze results.tsv, tune train.py hyperparameters, or troubleshoot GPU experiment failures."
---

## When to Use
- Cloning and setting up autoresearch from scratch
- Running the autonomous experimentation loop on a local GPU
- Monitoring experiment progress and reading results.tsv
- Modifying train.py architecture, optimizer, or hyperparameters
- Analyzing BPB trends and experiment history
- Troubleshooting GPU memory errors, crashes, or failed experiments
- Adapting autoresearch for consumer GPUs (RTX 3090/4090)

## Core Concepts

### The Experimentation Loop
An AI agent runs autonomously in a loop:
1. Read current `train.py` + experiment history in `results.tsv`
2. Propose a modification to `train.py` (the ONLY editable file)
3. Run a ~5-minute training experiment on GPU, measure validation BPB
4. BPB improved → git commit, log as KEEP. Worse or crashed → `git reset --hard`, log as REVERT.
5. Repeat indefinitely. ~12 experiments/hour, ~100 overnight on a single GPU.

### BPB (Bits-Per-Byte)
The sole optimization metric. Measures how well the model compresses text — lower is better. Calculated as `total_nats / (ln(2) × total_bytes)` over the validation set. Vocabulary-size-independent, so architectural changes that alter vocab size remain comparable.

### File Roles

| File | Role | Editable? |
|---|---|---|
| `train.py` | GPT model + optimizer + training loop (~26KB) | Yes — agent only |
| `prepare.py` | Data pipeline, tokenizer, eval harness | No — read-only |
| `program.md` | Agent system prompt / research directives | No — read-only |
| `results.tsv` | Experiment log (val_bpb, vram, status, desc) | Append-only |
| `analysis.ipynb` | Visualization notebook | User tool |

### Default Architecture (train.py)
- 8-layer GPT with grouped query attention (GQA)
- Flash Attention 3 (requires Hopper GPU — H100/H200)
- RoPE positional encoding, RMSNorm, SwiGLU-style MLP
- MuonAdamW hybrid optimizer (Muon for 2D params, AdamW for embeddings)
- 8192-vocab BPE tokenizer via rustbpe
- ~524K tokens/step batch size, 5-minute training budget

## Patterns & Examples

### Full Setup

```bash
# Clone the repo
git clone https://github.com/karpathy/autoresearch.git
cd autoresearch

# Create venv with uv
uv venv --python 3.11
# Linux/Mac:
source .venv/bin/activate
# Windows:
.venv\Scripts\activate

# Install PyTorch with CUDA 12.8
uv pip install torch==2.9.1 --index-url https://download.pytorch.org/whl/cu128

# Install remaining deps
uv pip install tiktoken pandas numpy matplotlib rustbpe kernels pyarrow requests

# Download and prepare data (climbmix-400b-shuffle from HuggingFace)
python prepare.py

# Verify GPU
python -c "import torch; print(torch.cuda.get_device_name(0)); print(f'{torch.cuda.get_device_properties(0).total_mem / 1e9:.1f} GB VRAM')"
```

### Running the Experiment Loop

```bash
# Start the autonomous loop (runs until killed)
uv run train.py > run.log 2>&1 &

# Monitor experiments live
tail -f results.tsv

# Quick pass/fail count
awk -F'\t' 'NR>1 {print $3}' results.tsv | sort | uniq -c

# Watch GPU utilization alongside
watch -n 5 nvidia-smi
```

### Analyzing Results

```python
import pandas as pd

df = pd.read_csv("results.tsv", sep="\t")
print(f"Total experiments: {len(df)}")
print(f"Keep rate: {(df['status'] == 'KEEP').mean():.1%}")
print(f"Best BPB: {df[df['status'] == 'KEEP']['val_bpb'].min():.4f}")
print(f"Peak VRAM: {df['max_vram_gb'].max():.1f} GB")

# Improvement trajectory — only kept experiments
keeps = df[df["status"] == "KEEP"].reset_index(drop=True)
print("\n--- Accepted Changes ---")
print(keeps[["val_bpb", "description"]].to_string())
```

### Quick Plot from CLI

```bash
python -c "
import pandas as pd, matplotlib.pyplot as plt
df = pd.read_csv('results.tsv', sep='\t')
keeps = df[df['status']=='KEEP']
plt.figure(figsize=(10, 5))
plt.plot(keeps.index, keeps['val_bpb'], 'g.-', linewidth=1.5)
plt.xlabel('Experiment #'); plt.ylabel('Validation BPB')
plt.title(f'AutoResearch Progress — Best: {keeps[\"val_bpb\"].min():.4f} BPB')
plt.grid(True, alpha=0.3)
plt.tight_layout()
plt.savefig('progress.png', dpi=150)
print('Saved progress.png')
"
```

### Key Tunable Parameters in train.py

```python
# Model architecture
n_layer = 8          # transformer depth (try 6-12)
n_embd = 512         # embedding dimension (try 384-768)
n_head = 8           # attention heads
n_kv_head = 4        # GQA key-value heads (must divide n_head)

# Training
batch_size = 64      # reduce first if OOM
learning_rate = 3e-4 # range: 1e-4 to 1e-3
weight_decay = 0.1
warmup_iters = 100
max_iters = 1000     # ~5 min on H100; scale to match your GPU
```

### Adapting for Consumer GPUs (RTX 3090/4090 — 24GB)

```python
# 1. Reduce model size to fit 24GB VRAM
n_layer = 6          # fewer layers
n_embd = 384         # smaller embedding dim
batch_size = 32      # half the batch size

# 2. Switch Flash Attention 3 → Flash Attention 2
# FA3 requires Hopper (H100/H200). Ampere (3090) and Ada (4090) use FA2.
# In the attention class, change:
#   from flash_attn_3 import flash_attn_func
# To:
#   from flash_attn import flash_attn_func

# 3. Adjust time budget for slower GPUs
# H100 does ~1000 iters in 5 min. A 4090 may need fewer iters
# or a longer TIME_BUDGET to get meaningful training signal.
max_iters = 600      # start here, tune based on actual timing
```

### Gradient Accumulation for Larger Effective Batch

```python
# If you can't fit a large batch in VRAM, accumulate gradients
accum_steps = 4      # effective batch = batch_size * accum_steps

for micro_step in range(accum_steps):
    logits, loss = model(X_micro, Y_micro)
    loss = loss / accum_steps  # normalize
    loss.backward()

optimizer.step()
optimizer.zero_grad()
```

## Common Mistakes
- **FA3 on non-Hopper GPU** — instant crash. Switch to `flash_attn` (FA2) for Ampere/Ada cards
- **Batch size too large** — reduce `batch_size` or `n_embd` first, not `n_layer` (depth matters more)
- **Editing prepare.py or program.md** — the agent expects these unchanged; only `train.py` is modifiable
- **Skipping `python prepare.py`** — missing data/tokenizer files cause cryptic import errors
- **Killing mid-experiment** — leaves dirty git state. Recover with `git reset --hard HEAD`
- **Ignoring VRAM column** — experiments near your GPU limit will OOM intermittently
- **max_iters too high on slower GPUs** — the 5-minute budget ensures fast iteration; going longer wastes the exploration budget
- **No `torch.cuda.is_available()` check** — silent CPU fallback is 100x slower
- **Not monitoring `run.log`** — stderr contains crash details the agent may not surface in results.tsv

## Quick Reference

```bash
# === SETUP ===
git clone https://github.com/karpathy/autoresearch.git && cd autoresearch
uv venv --python 3.11
source .venv/bin/activate              # Windows: .venv\Scripts\activate
uv pip install torch==2.9.1 --index-url https://download.pytorch.org/whl/cu128
uv pip install tiktoken pandas numpy matplotlib rustbpe kernels pyarrow requests
python prepare.py

# === RUN ===
uv run train.py > run.log 2>&1 &      # start loop
tail -f results.tsv                    # monitor live
awk -F'\t' 'NR>1{print $3}' results.tsv | sort | uniq -c  # pass/fail

# === GPU ===
nvidia-smi                             # snapshot
nvidia-smi -l 5                        # refresh every 5s
python -c "import torch; print(torch.cuda.get_device_name(0))"

# === RECOVER ===
git reset --hard HEAD                  # discard failed experiment
git log --oneline -20                  # see accepted experiments
git diff HEAD~1                        # what the last accepted change did

# === ANALYZE ===
python -c "import pandas as pd; df=pd.read_csv('results.tsv',sep='\t'); k=df[df['status']=='KEEP']; print(f'Best BPB: {k[\"val_bpb\"].min():.4f}  |  Keep rate: {len(k)}/{len(df)}')"
jupyter notebook analysis.ipynb        # full visualization

# === CONSUMER GPU CHEAT SHEET (24GB) ===
# train.py: n_layer=6, n_embd=384, batch_size=32, max_iters=600
# Replace: flash_attn_3 → flash_attn (FA2)
```
