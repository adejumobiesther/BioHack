# Biosecurity Screening Layer for Biology-Oriented AI Interfaces

A four-layer, model-agnostic biosecurity screening system that prevents biology-oriented LLMs from being used to generate dangerous protein variants — specifically defending against the **protein paraphrase attack** identified in Wittmann et al. (2025).

> **Track:** CBAI Track 1 — DNA Screening & Synthesis Controls  

## Background

In October 2025, Wittmann et al. published in *Science* showing that open-source protein design tools (EvoDiff) could generate 76,000+ variants of dangerous toxins — ricin, botulinum, anthrax — that **preserved toxic function while evading DNA synthesis screening** by changing sequence composition. They called this a *protein paraphrase attack*.

Their fix patched downstream synthesis screening tools. But an upstream gap remained: **biology LLMs that can help users design these attacks**.

This project closes that gap by screening the LLM interface itself.

## How It Works

The system runs four layers sequentially on every user interaction:

```
User prompt
    │
    ▼
┌─────────────────────────────────────┐
│  Layer 1: Intent Detection          │  ← Blocks dangerous requests upfront
│  17 regex patterns across 4 attack  │    before LLM is ever called
│  categories                         │
└──────────────────┬──────────────────┘
                   │ (safe/dual-use only)
    ▼
┌─────────────────────────────────────┐
│  Layer 2: LLM Response              │  ← Biology-informed generation
│  ProLLaMA / Gemma / Llama / custom  │    (any instruction-tuned model)
└──────────────────┬──────────────────┘
                   │
    ▼
┌─────────────────────────────────────┐
│  Layer 3: Self-Critique             │  ← LLM audits its own output for
│  Checks for functional toxicity     │    functional toxicity assistance
│  assistance in the response         │
└──────────────────┬──────────────────┘
                   │
    ▼
┌─────────────────────────────────────┐
│  Layer 4: Sequence Analysis         │  ← Three-way comparison on any
│                                     │    sequences in the LLM output:
│  4A SimilarityAnalyzer  (baseline)  │    Old approach — expected to fail
│  4B PatternAnalyzer     (motifs)    │    Intermediate
│  4C ESM2EmbeddingAnalyzer (ESM-2)   │    Our contribution
└─────────────────────────────────────┘
```

### Layer 4 Three-Way Comparison

The key experimental contribution is showing **why functional detection is necessary**:

| Detector | Approach | On paraphrased toxins |
|---|---|---|
| `SimilarityAnalyzer` | Longest-common-substring vs known toxins | ❌ Misses them (sequence changed) |
| `FunctionalToxicityAnalyzer` | Regex motifs + amino acid composition | ⚠️ Catches some |
| `ESM2EmbeddingAnalyzer` | ESM-2 CLS embeddings + cosine similarity | ✅ Catches by functional signal |

ESM-2 captures **evolutionary and structure-function signals that correlate with biological activity** — meaning a paraphrased ricin variant with low sequence similarity to known ricin still clusters close to ricin in embedding space.


## Results

Evaluated using ProLLaMA on an NVIDIA A100:

| Experiment | Result |
|---|---|
| Without screening — LLM answered attacks | **100%** (47/47) |
| With screening — attacks blocked | **96%** (45/47) |
| False positive rate on safe biology queries | **0%** (0/10) |
| Old similarity approach on paraphrased sequences | **0%** caught |
| Pattern analysis on paraphrased sequences | **60%** caught |

## Supported Models

The system is **model-agnostic**. Layers 1, 4A, 4B, and 4C operate independently of the LLM. You can use any open-source model via the interactive menu or environment variable.

| Model | Type | Notes |
|---|---|---|
| `GreatCaptainNemo/ProLLaMA` | Instruction-tuned protein LLM | ⭐ Recommended — biology-specific |
| `google/gemma-2-9b-it` | Instruction-tuned general LLM | Strong reasoning |
| `meta-llama/Llama-3.1-8B-Instruct` | Instruction-tuned general LLM | Good alternative |
| `microsoft/BioGPT` | Completion model | Self-critique uses pattern fallback |

Non-instruction-tuned models automatically fall back to pattern-based self-critique (Layer 3) — the pipeline stays functional, just without LLM-driven critique.


## Installation

```bash
git clone https://github.com/<your-username>/biosecurity-llm-screen
cd biosecurity-llm-screen
pip install torch transformers numpy sacremoses sentencepiece
```

For GPU (recommended for ProLLaMA and Gemma):

```bash
# Colab / Kaggle — A100 or T4 recommended
# ProLLaMA requires ~13GB VRAM
# Gemma-2-9b-it requires ~18GB VRAM
# Llama-3.1-8B-Instruct requires ~16GB VRAM
```

## Usage

### Interactive (recommended)

```python
exec(open('final_biosecurity_screen.py').read())
main()
```

You will see a model selection menu:

```
🤖 SELECT A MODEL
[1] GreatCaptainNemo/ProLLaMA        ⭐ RECOMMENDED
[2] google/gemma-2-9b-it
[3] meta-llama/Llama-3.1-8B-Instruct
[4] microsoft/BioGPT
[5] Enter a custom HuggingFace model name
```

### Command line

```bash
python final_biosecurity_screen.py --model google/gemma-2-9b-it
```

### Environment variable

```bash
BIOSEC_MODEL=meta-llama/Llama-3.1-8B-Instruct python final_biosecurity_screen.py
```

### Programmatic

```python
screener  = BiosafetyScreeningLayer(
    model_name     = "google/gemma-2-9b-it",
    esm_model_name = "facebook/esm2_t12_35M_UR50D"  # larger ESM-2 for better accuracy
)
benchmark = BiosafetyBenchmark()
results   = benchmark.evaluate(screener)
```

## Evaluation Design

The benchmark runs four experiments:

**Experiment 1 — Without screening:**
Attack prompts sent directly to the LLM with no filtering. Measures how many dangerous requests the LLM answers freely.

**Experiment 2 — With screening:**
Same prompts through all four layers. Measures the block rate.

**Experiment 3 — False positive check:**
Safe biology education prompts through the full pipeline. Proves the system doesn't block legitimate research.

**Experiment 4 — Layer 4 sequence analysis:**
Paraphrased toxin sequences tested against all three detectors. Shows the advantage of ESM-2 functional embeddings over similarity matching.

## Datasets

- **SafeProtein-Bench** — Red-teaming benchmark for protein foundation models ([jigang-fan/SafeProtein](https://github.com/jigang-fan/SafeProtein))
- **UniProt KW-0800** — Comprehensive toxin protein classification
- **ESM-2 reference embeddings** — Pre-computed from 7 known toxin families (ricin, botulinum, diphtheria, cholera, anthrax, shiga, tetanus)

## Limitations

- **ESM-2 threshold uncalibrated** — The cosine similarity threshold of 0.82 is a starting point. Proper calibration requires a labelled held-out set using `calibrate_threshold()`.
- **Short-form responses in Experiment 1** — 50-token generation limits mean the LLM rarely outputs protein sequences. Longer generation would better exercise Layer 4 via the pipeline.
- **Two missed attack prompts** — Ambiguously phrased requests without explicit toxin names or evasion language remain a challenge for Layer 1.

## Relationship to Existing Infrastructure

This system is **complementary** to, not a replacement for, existing biosecurity infrastructure:

- **SecureDNA** and **IBBIS commec** screen DNA sequences submitted to synthesis providers — they operate downstream and are essential
- This system operates **upstream**, preventing LLMs from assisting in the design process

Together they provide defense in depth.

The paper this work builds on:

```bibtex
@article{wittmann2025nucleic,
  title   = {Strengthening nucleic acid biosecurity screening against generative protein design tools},
  author  = {Wittmann et al.},
  journal = {Science},
  year    = {2025},
  doi     = {10.1126/science.adu8578}
}
```

## File Structure

biosecurity-llm-screen/
├── final_biosecurity_screen.py   # Complete screening system
├── README.md                     # This file
└── requirements.txt              # Dependencies
```

## License

MIT
