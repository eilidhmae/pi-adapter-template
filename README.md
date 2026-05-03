# pi-adapter-template

Canonical template for a Qwen3-Coder LoRA adapter shipped under the
[pi-tools](https://github.com/eilidhmae/pi-tools) ecosystem. Copy this
repo's structure when creating a new adapter — `pi-adapter-worker-go`,
`pi-adapter-worker-rust`, etc. — and fill in the dataset and config.

All adapters in this ecosystem are MIT-licensed, public, and portable
across MLX (Apple Silicon), PEFT (HF/CUDA/CPU), and GGUF (Ollama /
llama.cpp). See [pi-tools/MODELS.md](https://github.com/eilidhmae/pi-tools/blob/main/MODELS.md)
for how the released artifacts are consumed.

## What an adapter repo contains

```
pi-adapter-<name>/
├── LICENSE                              # MIT
├── README.md                            # what it is, install, eval results
├── DATASHEET.md                         # corpus, dates, hyperparams, eval, biases
├── adapter_config.json                  # PEFT-compatible loader sidecar
├── training/
│   ├── config.yaml                      # mlx_lm.lora hyperparams + layer targets
│   ├── prompt-template.md               # system prompt the adapter expects
│   └── scripts/
│       ├── build-dataset.py             # corpus → train/valid/test JSONL
│       ├── train.sh                     # mlx_lm.lora wrapper (M5 Max)
│       ├── merge.sh                     # adapter + base → merged safetensors
│       ├── convert-gguf.sh              # merged → GGUF Q4_K_M / Q5_K_M
│       ├── eval.py                      # held-out + format-compliance eval
│       └── release.sh                   # upload artifacts to GitHub Release
├── datasets/
│   ├── README.md                        # provenance + license of source corpora
│   ├── train.jsonl                      # if small/derivable; else only build script
│   ├── valid.jsonl
│   └── test.jsonl
├── eval/
│   ├── golden/                          # held-out prompts + expected behavior
│   └── results/                         # per-release eval outputs
└── .github/workflows/
    ├── lint.yml                         # JSONL schema, YAML lint, dataset stats
    └── release.yml                      # tag → expect 5 release assets uploaded
```

## Release artifacts (every tagged release)

| Asset                            | Consumer                           |
| -------------------------------- | ---------------------------------- |
| `adapter-mlx.safetensors`        | Apple Silicon via `mlx_lm`         |
| `adapter-peft.safetensors`       | HF Transformers + PEFT             |
| `adapter_config.json`            | PEFT loader sidecar                |
| `merged-q4_k_m.gguf`             | Ollama / llama.cpp                 |
| `merged-q5_k_m.gguf`             | Ollama / llama.cpp (higher Q)      |
| `SHA256SUMS`                     | Verification                       |

All built on the M5 Max via the scripts in `training/scripts/`.

## Recipe

1. Fork this template (`gh repo create eilidhmae/pi-adapter-<name> --template pi-adapter-template --public`).
2. Edit `training/config.yaml` and `training/prompt-template.md` for your domain.
3. Implement `training/scripts/build-dataset.py` to walk your corpus.
4. Run on M5 Max:
   ```bash
   ./training/scripts/build-dataset.py
   ./training/scripts/train.sh                      # ~60–90 min
   ./training/scripts/eval.py                       # held-out + format compliance
   ./training/scripts/merge.sh
   ./training/scripts/convert-gguf.sh
   ./training/scripts/release.sh v1
   ```
5. Update `DATASHEET.md` with corpus, hyperparams, eval results, and known biases.
6. Tag and push: `git tag <name>-v1 && git push --tags`. The release.yml
   workflow watches for the five artifacts to be attached.

## Why this template exists

Per-adapter repos give independent CI, independent release cadence, and
clean provenance. Fork from here so the directory structure, scripts, and
release contract stay consistent across every adapter — pi-tools and the
inference server make assumptions about both.
