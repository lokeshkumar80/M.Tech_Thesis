# 🎓 MTech Thesis - ASR Research

> **Goal:** Efficient ASR System for Children's Speech
> **Duration:** 1 Year | **Started:** May 2026

---

## 📌 Research Direction

Beginning from a broad literature survey of self-supervised and weakly-supervised speech foundation models (Whisper, XLSR, XLS-R, wav2vec 2.0) across children's speech, low-resource languages, and domain adaptation strategies, the research direction narrowed to a focused, well-scoped goal: building an **efficient, deployable ASR system for children's speech**. This is pursued by systematically compressing Whisper models - quantization and pruning, individually and combined - across the full parameter scale from 39M to 769M+, evaluated under a single rigorous, corrected protocol on the MyST children's speech corpus, spanning both vanilla (non-fine-tuned) and domain-fine-tuned checkpoints to isolate the effect of each compression technique cleanly.


---

## 📅 Weekly Research Log

### ✅ Week 1 | Literature Survey & Foundation Models Study

#### 📄 Papers Read

| # | Paper | Authors | Venue | Key Focus |
|---|-------|---------|-------|-----------|
| 1 | Kid-Whisper: Towards Bridging the Performance Gap in Automatic Speech Recognition for Children VS. Adults | Ahmed Adel Attia et al. | arXiv:2309.07927 | Children's ASR using Whisper fine-tuned on the MyST corpus; improved data preprocessing pipeline |
| 2 | Unsupervised Cross-lingual Representation Learning for Speech Recognition (XLSR) | Conneau et al. | Interspeech 2021 | Multilingual SSL pre-training, 53 languages |
| 3 | XLS-R: Self-supervised Cross-lingual Speech Representation Learning at Scale | Babu et al. | Interspeech 2022 | 128 languages, 436K hours, 300M-2B params |

---

#### 🔬 KID-Whisper - Key Takeaways

**Model Family Studied:** OpenAI Whisper (Tiny to Large-v3)

**MyST Corpus Preprocessing & Filtering Steps Understood:**
- Raw MyST corpus: 499 hours total, 244,069 utterances, 1,372 students (Grades 3-5)
- Annotated subset: ~240 hours; usable after quality filtering: **133h train / 21h dev / 25h test**
- Filtering criteria: removal of utterances with transcription mismatches, very short segments, and high noise frames
- Spoken by children ages 8-10; conversational dialogue with a virtual science tutor

**Whisper Zero-shot WER% on MyST and OGI Test Sets:**
*Source: Fan et al. 2024 [2] - Table 2*

| Model | Params | MyST Test WER% | OGI Test WER% |
|-------|--------|----------------|---------------|
| Whisper-tiny | 39M | 20.6 | 53.8 |
| Whisper-base | 74M | 16.8 | 38.0 |
| Whisper-small | 242M | 13.4 | 25.4 |
| Whisper-medium | 769M | 13.1 | 20.8 |
| Whisper-large | 1.55B | 12.5 | 22.9 |
| Whisper-large-v3 | 1.55B | 12.6 | 19.9 |

**After Fine-tuning on Children's Data (KID-Whisper paper, arXiv:2309.07927):**

| Model | Fine-tune Data | MyST Test WER% (zero-shot) | MyST Test WER% (fine-tuned) |
|-------|---------------|---------------------------|------------------------------|
| Whisper-small | MyST (KID-Whisper filtered) | 13.93% | **9.11%** |
| Whisper-medium | MyST (KID-Whisper filtered) | 13.23% | **8.61%** |

Note: KID-Whisper only fine-tuned and reported Small and Medium models. Large-v3 and Canary fine-tuning results are from Fan et al. 2024 (arXiv:2406.10507) which reports Whisper-largeV3 encoder fine-tuning at ~9.0-9.2% WER on MyST test. Canary 1B is reported zero-shot only (9.5%) in Fan et al. 2024 - no fine-tuned Canary result on MyST is publicly available.

**Key Observations:**
- Larger Whisper models do NOT always give best zero-shot children's WER (large vs large-v3 reversal on MyST)
- Fine-tuning on children's data gives ~30-50% relative WER reduction
- Domain gap between adult pre-training data and children's speech is the core challenge
- KID-Whisper specifically addresses bridging this gap with targeted fine-tuning strategies

---

#### 🔬 XLSR & XLS-R - Key Takeaways

**Base Architecture:** Both built on **wav2vec 2.0** (Baevski et al., NeurIPS 2020)
- CNN feature encoder (7 blocks, raw waveform to latent at 20ms stride)
- Shared product quantizer (cross-lingual discrete speech units)
- Transformer context network (24 layers, 1024 dims, 300M params)
- CTC head for ASR fine-tuning
- Pre-training: contrastive loss on masked latent representations

**XLSR-53 vs XLS-R Comparison:**
*Sources: Conneau et al. 2021 [3] (XLSR-53), Babu et al. 2022 [4] (XLS-R)*

| Property | XLSR-53 | XLS-R 0.3B | XLS-R 1B | XLS-R 2B |
|----------|---------|------------|----------|----------|
| Year | 2020 | 2021 | 2021 | 2021 |
| Parameters | 300M | 300M | 1B | 2B |
| Languages | 53 | 128 | 128 | 128 |
| Pre-train Hours | 56,000h | 436,000h | 436,000h | 436,000h |
| English % | ~78% | ~16% | ~16% | ~16% |
| CommonVoice WER% (avg) | ~14.3 | ~12.3 | ~10.7 | - |
| BABEL WER% (avg) | 44.1 | ~38.2 | ~32.6 | - |
| LS test-clean WER% | ~3.9 | ~4.4 | ~2.8 | ~2.7 |

**Pre-training Datasets:**
*Sources: Conneau et al. 2021 [3], Babu et al. 2022 [4], Ardila et al. 2020 [5], Pratap et al. 2020 [6], Wang et al. 2021 [7], Valk & Alumae 2021 [8]*

| Dataset | XLSR-53 | XLS-R | Hours | Hindi? |
|---------|---------|-------|-------|--------|
| CommonVoice v1 (38 langs) | ✅ | ❌ | ~2,000h | ❌ No |
| CommonVoice v6.1 (60 langs) | ❌ | ✅ | ~7,000h | ⚠️ Uncertain |
| BABEL (14-17 langs) | ✅ | ✅ | ~1,000h | ❌ No |
| MLS - Multilingual LibriSpeech | ✅ | ✅ | ~50,000h | ❌ No |
| VoxPopuli (23 European langs) | ❌ | ✅ | ~372,000h | ❌ No |
| VoxLingua107 (107 langs) | ❌ | ✅ | ~6,628h | ✅ Yes |
| **Hindi in pre-training?** | **❌ No** | **✅ Yes (VoxLingua107)** | | |

**English-only Alternatives (for English-only tasks):**
*Source: Babu et al. 2022 [4] - Table 3*

| Model | Pre-train Data | Hours | LS test-clean WER% |
|-------|---------------|-------|---------------------|
| wav2vec2-base | LibriSpeech | 960h | 3.4 |
| wav2vec2-large | LibriSpeech | 960h | 2.6 |
| wav2vec2-large-lv60k | Libri-Light | 60,000h | 2.1 |
| XLS-R 0.3B (English FT) | 436,000h multilingual | - | ~4.4 (worse) |
| XLS-R 1B (English FT) | 436,000h multilingual | - | ~2.8 (matches) |

**Hindi in XLSR/XLS-R:**
- XLSR-53: ❌ Zero Hindi data in pre-training
- XLS-R: ✅ Hindi present via VoxLingua107 (~62h avg per language, YouTube-sourced)
- For Hindi ASR, both models still require supervised fine-tuning on Hindi labeled data (e.g., CommonVoice Hindi ~14h validated)

---

### ✅ Week 2 | Corpus Setup & Baseline Evaluation

#### 🗂️ MyST Corpus Filtering (KID-Whisper Methodology)

Applied KID-Whisper filtering pipeline on LDC2021S05 - test split results (cross-verified against raw data):

| Filter Step | Removed | Remaining | Verified |
|---|---|---|---|
| Raw .flac files | - | 22,592 | ✅ |
| No transcription | -9,412 | 13,180 | ✅ |
| Flagged WER > 53% (FP16 adjusted) | -1,067 | 12,113 | ✅ |
| Non-speech tags (`<DISCARD>`, `<SILENCE>`, `<NO_SIGNAL>`) | -380 | 11,733 | ✅ |
| < 3 words (after tag stripping) | -1,318 | 10,415 | ✅ |
| **KEPT** | - | **10,415 utterances (26.1h)** | ✅ |

**Note on flagging threshold:** KID-Whisper paper uses 50% WER threshold with full-precision Whisper-Large. We run Whisper-Large in FP16 (8GB VRAM constraint), which produces slightly higher WER on borderline files. Threshold adjusted to 53% to match paper's reported 83-84 minutes of removed audio (our result: 83.4 minutes). Script: `scripts/clean_whisper_large_flags.py`

**Note on non-speech filtering:** Only files where the entire transcription is one of three exact tags (`<DISCARD>`, `<SILENCE>`, `<NO_SIGNAL>`) are removed. Files containing tags within speech (e.g. `<BREATH>`, `<LAUGH>`) have tags stripped but are kept. Word count filter runs on cleaned text after stripping.

- Filtered utterance counts (flac+trn pairs, verified):

| Split | Files | Duration | Filters Applied | Status |
|---|---|---|---|---|
| train | 57,687 | 136.9h | all 4 filters + Filter 5 (>30s discard) | ✅ Final |
| development | 9,017 | 21.1h | all 4 filters + Filter 5 (>30s discard) | ✅ Final |
| test | 10,415 | 26.12h | all 4 filters only - **Filter 5 (>30s discard) NOT applied** | ✅ Final |

- WER flagging applied to all splits: train (2,823 flagged), dev (1,046 flagged), test (1,067 flagged) - scripts: `generate_flags_partition.py`, `clean_flags_partition.py`
- Filter 5 (>30s discard) added to match KID-Whisper methodology, applied to **train and development only** (per `preprocess_myst.py`'s `PARTITIONS = ["train", "development"]`) - confirmed by max duration: train=30.00s exactly, dev=29.95s
- **Correction (identified during later dataset verification work):** the original framing above ("test ... via chunking") was inaccurate. Filter 5 was never run on the test partition - `filtered_test` retains utterances up to 111.36s, with 2.70% (281 of 10,415) exceeding 30s. Concatenation does not remove these; per the buffer-guard logic in `preprocess_myst.py` Phase 2, a single utterance already >30s passes through as its own standalone chunk, unmodified. This is the direct origin of the 281-chunk (7.07% of `concatenated_test`) truncation issue discovered and fixed in Week 8-10 (see Dataset Composition & Preprocessing Verification section above, and thesis Chapter 2 §2.2.5-2.2.6 for the full mechanism and five-point consistency verification)
- KID-Whisper reports train 132.5h / dev 21h - our results (136.9h / 21.1h) are close; remaining gap due to FP16 vs FP32 flagging difference
- Concatenated filtered test utterances into 30-second chunks for Whisper inference: 3,972 chunks
- `myst_train_text.txt` contains 59,842 lines - matches filtered train count exactly (cross-verified)

---

### ✅ Week 3 | Dataset Composition & Preprocessing Verification

**Script:** `23_dataset_filtering_report.py` (independently verifies corpus statistics via direct file scanning, cross-referenced against `preprocess_myst.py`'s actual filtering/concatenation logic)

#### Corpus Statistics by Split

| Split | #Utterances | Hours | Avg Dur (s) | Avg Words | % Short (<3 words) | % Long (>30s) | Unique Sessions |
|---|---|---|---|---|---|---|---|
| filtered_train | 57,687 | 136.88 | 8.54 | 17.30 | 0.00% | 0.00% | 2,618 |
| filtered_dev | 9,017 | 21.09 | 8.42 | 17.11 | 0.00% | 0.00% | 435 |
| filtered_test | 10,415 | 26.12 | 9.03 | 18.26 | 0.00% | 2.70% | 504 |
| concatenated_test | 3,972 | 26.12 | 23.67 | 47.88 | 0.00% | 7.07% | 504 |

*`%<3wds` reads 0.00% across all splits because the <3-word filter (Filter 4 in `preprocess_myst.py`) was already applied upstream when `filtered/` was generated - `min=3` words confirms nothing below threshold remains. This is the report correctly detecting an already-satisfied filter, not a null result.*

#### Concatenation Algorithm (from `preprocess_myst.py`, Phase 2)

Utterances within each session are buffered and flushed once the running duration crosses 30s:

```
for utterance in session_utterances (in order):
    if buffer_duration + utterance.duration > 30s AND buffer non-empty:
        flush buffer now (WITHOUT this utterance)
    add utterance to buffer
    if buffer_duration >= 30s:
        flush buffer now
```

Critically, the "flush before" check only fires when the buffer already has content. If a single utterance is itself already >30s, the buffer is empty when it arrives, so nothing flushes first - the long utterance passes through as its own standalone chunk, completely unmodified. This is the direct mechanism behind the >30s chunks in `concatenated_test`.

**Note:** `preprocess_myst.py`'s `PARTITIONS = ["train", "development"]` and its `__main__` block explicitly skips Phase 2 for train/dev (`# phase2_concatenate() - skipped - not needed for train/dev`). Only the **test** partition was ever concatenated (via a separate run/script), which is why Wanda calibration in `22_wanda_pruning.py` correctly sources from `data/filtered/train` rather than a nonexistent `data/concatenated/train`.

#### Five-Point Consistency Verification

Cross-checking `filtered_test` against `concatenated_test` confirms the concatenation pipeline preserved all content correctly, with zero loss or cross-session merging:

1. **Total hours preserved exactly**: 26.12h = 26.12h (concatenation is pure regrouping, no audio lost)
2. **Session count preserved exactly**: 504 = 504 (concatenation groups *within* a session, never merges *across* sessions)
3. **Overshoot chunk count matches long-utterance count**: 2.70% of 10,415 ≈ 281 chunks ≈ 7.07% of 3,972 (the >30s chunks in `concatenated_test` are exactly the >30s utterances in `filtered_test`, passed through unchanged per the buffer-guard mechanism above)
4. **Max duration identical pre/post concatenation**: 111.36s = 111.36s (the longest chunk in `concatenated_test` IS the longest raw utterance in `filtered_test`, unmodified)
5. **Average duration arithmetic checks out**: 10,415 / 3,972 = 2.62 utterances/chunk; 2.62 × 9.03s (avg utterance duration) ≈ 23.67s (matches the reported `concatenated_test` average exactly)

This independently confirms the **281-chunk (7.07%) truncation issue** originally discovered manually in Week 8-10 - now verified numerically via a completely separate measurement method (direct corpus scanning vs. the original manual chunk-length inspection), strengthening confidence in the corrected evaluation protocol's necessity and correctness.

---

### ✅ Week 4-6 | Vanilla Whisper PTQ: Comprehensive Quantization Study

#### Overview

Post-training quantization (PTQ) sweep applied to vanilla (non-fine-tuned)
OpenAI Whisper checkpoints spanning the full model family -- Tiny.en, Tiny
(multilingual), Base.en, Base (multilingual), Small.en, Small
(multilingual), Medium.en, Medium (multilingual), Large-v2, and Large-v3 --
using the corrected evaluation protocol (see below). This complements the
KID-Whisper fine-tuned model results by isolating the effect of domain
fine-tuning: same architectures, same PTQ methods, same test set, only the
training regime differs. All ten models are now fully swept, spanning
roughly a 40x range in parameter count (39M to 1,550M).

Scripts: `scripts/20_vanilla_medium_ptq.py` (Tiny.en, Tiny ML, Base.en,
Base ML, Small.en, Small ML, Medium.en, Medium ML -- every model with an
English-only/multilingual pair) and `scripts/27_vanilla_whisper_large_ptq.py`
(Large-v3 and Large-v2, kept separate since neither Large version has an
English-only variant and both need a smaller pipeline batch size to fit
8GB VRAM).

#### Evaluation Protocol

Uses `transformers.pipeline("automatic-speech-recognition", ...)` with
`chunk_length_s=30`, `num_beams=5`, `do_sample=False`, built from a
generator of file paths rather than manually loaded/padded audio tensors.
This is the corrected protocol (matches the fix applied to
`scripts/18_kid_whisper_ptq.py`) that resolved a truncated-chunk problem
present in an earlier manual `processor()` + `model.generate()` loop. WER is
computed with `EnglishTextNormalizer` (Radford et al., 2022) [10] and
`jiwer`, and cross-verified with `calculate_wer.py` on every run.

Test set: MyST children's speech corpus, 3,972 concatenated 30-second test
chunks (same set used throughout the thesis for the KID-Whisper experiments).

The quantization logic (`quantize_model()`, `per_channel_scale()`,
`lut_quantize()`) contains no model-conditional branching -- these functions
take only `(model, method)` and never reference `args.model_id` or any
other model-specific state. The only places `args.model_id` is used are
output naming, processor/checkpoint loading, and the `language`/`task`
generation kwargs for multilingual models. This was verified directly by
grepping the script for every `args.model_id` reference and confirming none
fall inside the quantization functions, so any difference in outcome
between models reflects differences in the models' actual weights, not
differences in how they were processed.

RTF (real-time factor) is `total_time / (n_chunks * 30)`, i.e. processing
time relative to the 30-second duration of each test chunk. Actual Size
(MB) is the measured in-memory footprint of the quantized model (buffers
plus parameters). Theoretical Size (MB) is the minimum possible footprint
at the method's nominal bit-width (`n_params * bits / 8`, converted to MB),
ignoring bias/embedding overhead and, for `bitsandbytes` methods, ignoring
the outlier-isolation exceptions in LLM.int8() [13] that keep a small
fraction of weights at higher precision. Actual size exceeds theoretical
size for the lookup-table-based naive/percentile methods below 8 bits,
since those store dequantization indices in `int8`/`uint8` buffers
regardless of the nominal bit-width; the `_packed` variants (true nibble
packing) and `bitsandbytes` methods both achieve actual sizes close to
theoretical.

#### Paper Reference Baselines

Zero-shot (vanilla, no fine-tuning) WER on the MyST test set, from Attia et
al. (2024), KID-Whisper: Towards Bridging the Performance Gap in Automatic
Speech Recognition for Children's Speech via Domain Adaptation [1], Table 3
and Table 4, verified directly against the paper's PDF text (not the
originally shared table image, which was found to contain one OCR error --
see the note below the table):

| Model | Paper zero-shot WER on MyST |
|---|---|
| Tiny | 21.16% |
| Tiny.en | 18.34% |
| Base | 18.54% |
| Base.en | 15.57% |
| Small (ML) | 14.06% |
| Small.en | 13.93% |
| Medium (ML) | 12.90% |
| Medium.en | 13.23% |
| Large-v2 | 12.80% |
| Large-v3 | 12.60% [2] |

Large-v3's reference is not in Attia et al. (2024)'s Table 3, which covers
Tiny through Large-V2 only, since Large-V3 was released after the paper.
The 12.60% figure instead comes from Fan, Zheng, & Alwan (2024) [2], a
later children's-ASR benchmarking paper that does report Large-v3 zero-shot
performance on MyST. Every other reference in this table is from Attia et
al. (2024) [1] directly. Base's value (18.54%) was originally transcribed
as 20.40% from an OCR read of the shared table image; every other value in
that image row matched the source PDF exactly, but this one cell did not.
The correct value, 18.54%, was confirmed by fetching and reading the
paper's PDF text directly and is used throughout this document and in the
`PAPER_WER` lookup in `scripts/20_vanilla_medium_ptq.py`. The paper does
not state what numerical precision (FP16 vs FP32) was used for its
zero-shot baseline evaluations, nor exact parameter counts for each model
size; it states only that training was performed on Nvidia A6000 (50GB)
GPUs.

#### Reproduction of Paper Baselines (this work)

FP16 baseline WER obtained under the corrected protocol, full 3,972-chunk
test set, compared against the paper's zero-shot numbers:

| Model | Our FP16 WER | Paper WER | Gap |
|---|---|---|---|
| Tiny.en | 19.94% | 18.34% [1] | +1.60 pp |
| Tiny (ML) | 22.72% | 21.16% [1] | +1.56 pp |
| Base.en | 17.20% | 15.57% [1] | +1.63 pp |
| Base (ML) | 19.65% | 18.54% [1] | +1.11 pp |
| Small.en | 14.51% | 13.93% [1] | +0.58 pp |
| Small (ML) | 14.82% | 14.06% [1] | +0.76 pp |
| Medium.en | 13.45% | 13.23% [1] | +0.22 pp |
| Medium (ML) | 13.79% | 12.90% [1] | +0.89 pp |
| Large-v3 | 13.17% | 12.60% [2] | +0.57 pp |
| Large-v2 | 13.26% | 12.80% [1] | +0.46 pp |

All ten reproductions land within about 1.7 percentage points of the
published zero-shot numbers, confirming the corrected evaluation protocol
is sound across the full model family. The three smallest models, Tiny.en,
Tiny (ML), and Base.en, show the three largest gaps (+1.60 pp, +1.56 pp,
and +1.63 pp respectively), consistent with a broader pattern in this
study of smaller models producing more erratic, less predictable behavior
even before any quantization is applied.

#### Quantization Methods Tested

Naive (absmax) and percentile-clipped (99.9th percentile) variants at INT8,
INT4, INT2, INT1, FP8 (E4M3), FP4 (E2M1), FP2 (E1M0), and FP1 (sign-only);
production `bitsandbytes` INT8/NF4/FP4 [14]; and true 4-bit nibble-packed
FP4/INT4 (0.5 bytes/weight, verified bit-identical in accuracy to the
lookup-table equivalents on every model tested, see Finding 3). The
ultra-low-bit INT2/INT1/FP2/FP1 formats were run in full only on the four
smallest models (Tiny.en, Tiny ML, Base.en, Base ML); they were not run on
Small/Medium/Large since near-certain collapse was expected there and
confirmed unnecessary to verify further once collapse was established at
the more moderate bit-widths. Note that `bitsandbytes` has no plain INT4
mode -- its two 4-bit formats are NF4 and FP4 only.

Result tables below list methods in a fixed order for readability: FP16
baseline, then the naive-quantization methods from 8-bit down to 1-bit
(INT8, FP8, BnB INT8, INT4/packed, FP4/packed, BnB FP4, BnB NF4, INT2, FP2,
INT1, FP1), then the percentile-clipped methods in the same bit-width
order. RTF is `total_time / (n_chunks * 30)`; Actual Size (MB) is the
measured model footprint; Theoretical Size (MB) is the minimum possible
footprint at that method's nominal bit-width (see Evaluation Protocol
above for how these are computed and why actual can exceed theoretical for
non-packed low-bit methods).

#### Results: Whisper Tiny.en (22 of 24 methods; INT1/FP1 skipped)

The smallest model in the study (39M parameters).

| Method | WER | Delta vs FP16 | RTF | Actual (MB) | Theoretical (MB) | Status |
|---|---|---|---|---|---|---|
| FP16 baseline | 19.94% | -- | 0.0065 | 72.0 | 72.10 | -- |
| INT8 naive | 19.40% | -0.54 pp | 0.0071 | 75.5 | 36.05 | clean, beats FP16 |
| FP8 naive | 19.18% | -0.76 pp | 0.0071 | 75.5 | 36.05 | clean, beats FP16 |
| BnB INT8 [14][13] | 19.51% | -0.43 pp | 0.0118 | 56.3 | 36.05 | clean, beats FP16 |
| INT4 naive | 210.67% | +190.73 pp | 0.0248 | 75.5 | 18.02 | breakdown |
| INT4 packed | 210.67% | +190.73 pp | 0.0300 | 58.1 | 18.02 | breakdown (identical) |
| FP4 naive | 76.21% | +56.27 pp | 0.0171 | 75.5 | 18.02 | collapsed |
| FP4 packed | 76.21% | +56.27 pp | 0.0191 | 58.1 | 18.02 | collapsed (identical) |
| BnB FP4 [14] | 25.95% | +6.01 pp | 0.0079 | 48.4 | 18.02 | degraded |
| BnB NF4 [14] | 22.98% | +3.04 pp | 0.0082 | 48.4 | 18.02 | degraded |
| INT2 naive | 852.53% | +832.59 pp | 0.0348 | 75.5 | 9.01 | breakdown |
| FP2 naive | 923.40% | +903.46 pp | 0.0408 | 75.5 | 9.01 | breakdown |
| INT1 naive | 100.00% | +80.06 pp | 0.0347 | 75.5 | 4.51 | degenerate |
| FP1 naive | 100.00% | +80.06 pp | 0.0144 | 75.5 | 4.51 | degenerate |
| INT8 percentile99.9 | 174.95% | +155.01 pp | 0.0201 | 75.5 | 36.05 | breakdown |
| FP8 percentile99.9 | 198.73% | +178.79 pp | 0.0211 | 75.5 | 36.05 | breakdown |
| INT4 percentile99.9 | 574.30% | +554.36 pp | 0.0337 | 75.5 | 18.02 | breakdown |
| FP4 percentile99.9 | 459.63% | +439.69 pp | 0.0375 | 75.5 | 18.02 | breakdown |
| INT2 percentile99.9 | 923.27% | +903.33 pp | 0.0345 | 75.5 | 9.01 | breakdown |
| FP2 percentile99.9 | 923.39% | +903.45 pp | 0.0408 | 75.5 | 9.01 | breakdown |
| INT1 percentile99.9 | 100.00% | +80.06 pp | 0.0340 | 75.5 | 4.51 | degenerate |
| FP1 percentile99.9 | 100.00% | +80.06 pp | 0.0143 | 75.5 | 4.51 | degenerate |

Three separate methods beat the FP16 baseline outright on Tiny.en (FP8
naive, INT8 naive, and BnB INT8), all by a meaningful margin -- this
corrects an earlier informal summary made mid-sweep that mistakenly
reported no method beating FP16 on this model; see Finding 5 for the
corrected cross-model picture. Notably, FP4 naive collapses here (76.21%)
where it stayed the "safe" graceful-degradation choice on every larger
model tested (see Finding 2 and Finding 7); at 39M parameters, the
grid-shape protection that FP4 provides at larger scales is no longer
sufficient on its own. BnB INT8's actual size (56.3MB) sits between the
theoretical INT8 size (36.05MB) and the naive/pct LUT-based actual size
(75.5MB), reflecting `bitsandbytes`' outlier-isolation design keeping a
small fraction of weights at higher precision rather than a pure 8-bit
grid.

#### Results: Whisper Tiny (Multilingual) (22 of 24 methods; both INT1 and FP1 run)

| Method | WER | Delta vs FP16 | RTF | Actual (MB) | Theoretical (MB) | Status |
|---|---|---|---|---|---|---|
| FP16 baseline | 22.72% | -- | 0.0065 | 72.0 | 72.10 | -- |
| INT8 naive | 23.00% | +0.28 pp | 0.0075 | 75.5 | 36.05 | clean |
| FP8 naive | 23.46% | +0.74 pp | 0.0076 | 75.5 | 36.05 | clean |
| BnB INT8 [14][13] | 22.83% | +0.11 pp | 0.0125 | 56.3 | 36.05 | clean (does not beat FP16) |
| INT4 naive | 79.93% | +57.21 pp | 0.0097 | 75.5 | 18.02 | collapsed |
| INT4 packed | 79.93% | +57.21 pp | 0.0118 | 58.1 | 18.02 | collapsed (identical) |
| FP4 naive | 120.19% | +97.47 pp | 0.0233 | 75.5 | 18.02 | breakdown |
| FP4 packed | 120.19% | +97.47 pp | 0.0254 | 58.1 | 18.02 | breakdown (identical) |
| BnB FP4 [14] | 61.20% | +38.48 pp | 0.0111 | 48.4 | 18.02 | degraded |
| BnB NF4 [14] | 39.74% | +17.02 pp | 0.0104 | 48.4 | 18.02 | degraded |
| INT2 naive | 101.86% | +79.14 pp | 0.0346 | 75.5 | 9.01 | breakdown |
| FP2 naive | 327.34% | +304.62 pp | 0.0422 | 75.5 | 9.01 | breakdown |
| INT1 naive | 396.17% | +373.45 pp | 0.0342 | 75.5 | 4.51 | breakdown |
| FP1 naive | 100.00% | +77.28 pp | 0.0414 | 75.5 | 4.51 | degenerate |
| INT8 percentile99.9 | 351.56% | +328.84 pp | 0.0290 | 75.5 | 36.05 | breakdown |
| FP8 percentile99.9 | 379.71% | +356.99 pp | 0.0309 | 75.5 | 36.05 | breakdown |
| INT4 percentile99.9 | 380.78% | +358.06 pp | 0.0283 | 75.5 | 18.02 | breakdown |
| FP4 percentile99.9 | 603.37% | +580.65 pp | 0.0414 | 75.5 | 18.02 | breakdown |
| INT2 percentile99.9 | 100.09% | +77.37 pp | 0.0342 | 75.5 | 9.01 | degenerate |
| FP2 percentile99.9 | 893.58% | +870.86 pp | 0.0428 | 75.5 | 9.01 | breakdown |
| INT1 percentile99.9 | 396.17% | +373.45 pp | 0.0355 | 75.5 | 4.51 | breakdown |
| FP1 percentile99.9 | 100.00% | +77.28 pp | 0.0413 | 75.5 | 4.51 | degenerate |

No method beats FP16 on Tiny (ML); the closest is BnB INT8, landing 0.11
percentage points worse. INT4 naive is far less severe here (79.93%) than
on Tiny.en (210.67%) -- an early sign, confirmed more broadly in Finding 7,
that severity at this smallest scale does not track a simple EN-versus-ML
or size-based rule.

#### Results: Whisper Base.en (22 of 24 methods; both INT1 and FP1 run)

| Method | WER | Delta vs FP16 | RTF | Actual (MB) | Theoretical (MB) | Status |
|---|---|---|---|---|---|---|
| FP16 baseline | 17.20% | -- | 0.0096 | 138.4 | 138.47 | -- |
| INT8 naive | 17.38% | +0.18 pp | 0.0109 | 122.1 | 69.24 | clean |
| FP8 naive | 17.61% | +0.41 pp | 0.0104 | 122.1 | 69.24 | clean |
| BnB INT8 [14][13] | 17.02% | -0.18 pp | 0.0171 | 96.5 | 69.24 | clean, beats FP16 |
| INT4 naive | 518.42% | +501.22 pp | 0.0528 | 122.1 | 34.62 | breakdown |
| INT4 packed | 518.42% | +501.22 pp | 0.0625 | 88.4 | 34.62 | breakdown (identical) |
| FP4 naive | 31.18% | +13.98 pp | 0.0157 | 122.1 | 34.62 | degraded |
| FP4 packed | 31.18% | +13.98 pp | 0.0175 | 88.4 | 34.62 | degraded (identical) |
| BnB FP4 [14] | 21.11% | +3.91 pp | 0.0106 | 75.5 | 34.62 | degraded |
| BnB NF4 [14] | 18.16% | +0.96 pp | 0.0108 | 75.5 | 34.62 | clean |
| INT2 naive | 102.24% | +85.04 pp | 0.0550 | 122.1 | 17.31 | breakdown |
| FP2 naive | 884.27% | +867.07 pp | 0.0640 | 122.1 | 17.31 | breakdown |
| INT1 naive | 893.03% | +875.83 pp | 0.0534 | 122.1 | 8.65 | breakdown |
| FP1 naive | 919.35% | +902.15 pp | 0.0626 | 122.1 | 8.65 | breakdown |
| INT8 percentile99.9 | 171.92% | +154.72 pp | 0.0330 | 122.1 | 69.24 | breakdown |
| FP8 percentile99.9 | 178.23% | +161.03 pp | 0.0326 | 122.1 | 69.24 | breakdown |
| INT4 percentile99.9 | 396.04% | +378.84 pp | 0.0506 | 122.1 | 34.62 | breakdown |
| FP4 percentile99.9 | 236.68% | +219.48 pp | 0.0466 | 122.1 | 34.62 | breakdown |
| INT2 percentile99.9 | 133.44% | +116.24 pp | 0.0542 | 122.1 | 17.31 | breakdown |
| FP2 percentile99.9 | 933.73% | +916.53 pp | 0.0637 | 122.1 | 17.31 | breakdown |
| INT1 percentile99.9 | 893.03% | +875.83 pp | 0.0532 | 122.1 | 8.65 | breakdown |
| FP1 percentile99.9 | 919.35% | +902.15 pp | 0.0631 | 122.1 | 8.65 | breakdown |

INT4 naive (518.42%) is the single worst naive-4-bit result of any English-
only model in the study, exceeding even Tiny.en's INT4 naive (210.67%)
despite Base.en having nearly twice as many parameters -- see Finding 7 for
the cross-model discussion of this non-monotonic pattern. This is also the
only one of the four smallest models where INT4 naive is worse than INT4
percentile clipping (518.42% vs 396.04%), the same directional reversal
documented at much larger scale on Large-v2 and Large-v3 (see Finding 6);
see Finding 8 for the combined discussion.

#### Results: Whisper Base (Multilingual) (22 of 24 methods; both INT1 and FP1 run)

| Method | WER | Delta vs FP16 | RTF | Actual (MB) | Theoretical (MB) | Status |
|---|---|---|---|---|---|---|
| FP16 baseline | 19.65% | -- | 0.0097 | 138.4 | 138.47 | -- |
| INT8 naive | 19.54% | -0.11 pp | 0.0109 | 122.1 | 69.24 | clean, beats FP16 |
| FP8 naive | 20.82% | +1.17 pp | 0.0111 | 122.1 | 69.24 | clean |
| BnB INT8 [14][13] | 18.82% | -0.83 pp | 0.0166 | 96.5 | 69.24 | clean, beats FP16 |
| INT4 naive | 134.47% | +114.82 pp | 0.0282 | 122.1 | 34.62 | breakdown |
| INT4 packed | 134.47% | +114.82 pp | 0.0333 | 88.4 | 34.62 | breakdown (identical) |
| FP4 naive | 113.41% | +93.76 pp | 0.0310 | 122.1 | 34.62 | breakdown |
| FP4 packed | 113.41% | +93.76 pp | 0.0329 | 88.4 | 34.62 | breakdown (identical) |
| BnB FP4 [14] | 26.19% | +6.54 pp | 0.0114 | 75.5 | 34.62 | degraded |
| BnB NF4 [14] | 23.97% | +4.32 pp | 0.0121 | 75.5 | 34.62 | degraded |
| INT2 naive | 916.66% | +897.01 pp | 0.0552 | 122.1 | 17.31 | breakdown |
| FP2 naive | 100.00% | +80.35 pp | 0.0647 | 122.1 | 17.31 | degenerate |
| INT1 naive | 232.31% | +212.66 pp | 0.0526 | 122.1 | 8.65 | breakdown |
| FP1 naive | 100.00% | +80.35 pp | 0.0615 | 122.1 | 8.65 | degenerate |
| INT8 percentile99.9 | 83.45% | +63.80 pp | 0.0223 | 122.1 | 69.24 | breakdown |
| FP8 percentile99.9 | 87.59% | +67.94 pp | 0.0233 | 122.1 | 69.24 | breakdown |
| INT4 percentile99.9 | 250.55% | +230.90 pp | 0.0448 | 122.1 | 34.62 | breakdown |
| FP4 percentile99.9 | 387.31% | +367.66 pp | 0.0584 | 122.1 | 34.62 | breakdown |
| INT2 percentile99.9 | 933.70% | +914.05 pp | 0.0545 | 122.1 | 17.31 | breakdown |
| FP2 percentile99.9 | 100.00% | +80.35 pp | 0.0646 | 122.1 | 17.31 | degenerate |
| INT1 percentile99.9 | 232.31% | +212.66 pp | 0.0527 | 122.1 | 8.65 | breakdown |
| FP1 percentile99.9 | 100.00% | +80.35 pp | 0.0616 | 122.1 | 8.65 | degenerate |

Base (ML) shows the largest bnb-beats-FP16 margin of any small model (BnB
INT8 at -0.83 pp) and is the only model in the study where both FP1 *and*
FP2 land at exactly 100.00% WER for both naive and percentile variants --
see the discussion of this pattern's inconsistency across models in
Finding 9.

#### Results: Whisper Small.en (14 methods)

| Method | WER | Delta vs FP16 | RTF | Actual (MB) | Theoretical (MB) | Status |
|---|---|---|---|---|---|---|
| FP16 baseline | 14.51% | -- | 0.0198 | 461.1 | 461.01 | -- |
| INT8 naive | 14.64% | +0.13 pp | 0.0227 | 310.6 | 230.50 | clean |
| FP8 naive | 14.89% | +0.38 pp | 0.0229 | 310.6 | 230.50 | clean |
| BnB INT8 [14][13] | 14.45% | -0.06 pp | 0.0363 | 272.1 | 230.50 | clean, beats FP16 |
| INT4 naive | 56.65% | +42.14 pp | 0.0519 | 310.6 | 115.25 | collapsed |
| INT4 packed | 56.65% | +42.14 pp | 0.0610 | 197.0 | 115.25 | collapsed (identical) |
| FP4 naive | 19.28% | +4.77 pp | 0.0285 | 310.6 | 115.25 | degraded |
| FP4 packed | 19.28% | +4.77 pp | 0.0316 | 197.0 | 115.25 | degraded (identical) |
| BnB FP4 [14] | 14.52% | +0.01 pp | 0.0218 | 177.6 | 115.25 | clean |
| BnB NF4 [14] | 15.06% | +0.55 pp | 0.0229 | 177.6 | 115.25 | clean |
| INT8 percentile99.9 | 54.61% | +40.10 pp | 0.0464 | 310.6 | 230.50 | collapsed |
| FP8 percentile99.9 | 55.56% | +41.05 pp | 0.0484 | 310.6 | 230.50 | collapsed |
| INT4 percentile99.9 | 115.72% | +101.21 pp | 0.0742 | 310.6 | 115.25 | total breakdown |
| FP4 percentile99.9 | 71.15% | +56.64 pp | 0.0651 | 310.6 | 115.25 | collapsed |

#### Results: Whisper Small (Multilingual) (12 methods)

| Method | WER | Delta vs FP16 | RTF | Actual (MB) | Theoretical (MB) | Status |
|---|---|---|---|---|---|---|
| FP16 baseline | 14.82% | -- | 0.0199 | 461.1 | 461.01 | -- |
| INT8 naive | 15.09% | +0.27 pp | 0.0225 | 310.6 | 230.50 | clean |
| FP8 naive | 15.59% | +0.77 pp | 0.0245 | 310.6 | 230.50 | clean |
| BnB INT8 [14][13] | 15.38% | +0.56 pp | 0.0384 | 272.1 | 230.50 | clean |
| INT4 naive | 37.55% | +22.73 pp | 0.0421 | 310.6 | 115.25 | collapsed |
| FP4 naive | 19.47% | +4.65 pp | 0.0307 | 310.6 | 115.25 | degraded |
| BnB FP4 [14] | 16.34% | +1.52 pp | 0.0220 | 177.6 | 115.25 | clean |
| BnB NF4 [14] | 14.53% | -0.29 pp | 0.0214 | 177.6 | 115.25 | clean, beats FP16 |
| INT8 percentile99.9 | 68.63% | +53.81 pp | 0.0549 | 310.6 | 230.50 | collapsed |
| FP8 percentile99.9 | 73.06% | +58.24 pp | 0.0596 | 310.6 | 230.50 | collapsed |
| INT4 percentile99.9 | 189.11% | +174.29 pp | 0.0968 | 310.6 | 115.25 | total breakdown |
| FP4 percentile99.9 | 107.76% | +92.94 pp | 0.0874 | 310.6 | 115.25 | total breakdown |

#### Results: Whisper Medium.en (14 methods, all clean)

The only model in the entire study that stays clean at every configuration
tested.

| Method | WER | Delta vs FP16 | RTF | Actual (MB) | Theoretical (MB) | Status |
|---|---|---|---|---|---|---|
| FP16 baseline | 13.45% | -- | 0.0462 | 1456.9 | 1457.02 | -- |
| INT8 naive | 13.58% | +0.13 pp | 0.0527 | 836.7 | 728.51 | clean |
| FP8 naive | 13.69% | +0.24 pp | 0.0525 | 836.7 | 728.51 | clean |
| BnB INT8 [14][13] | 13.70% | +0.25 pp | 0.0793 | 784.9 | 728.51 | clean |
| INT4 naive | 14.10% | +0.65 pp | 0.0542 | 836.7 | 364.26 | clean |
| INT4 packed | 14.10% | +0.65 pp | 0.0642 | 475.4 | 364.26 | clean (identical) |
| FP4 naive | 13.48% | +0.03 pp | 0.0650 | 836.7 | 364.26 | clean |
| FP4 packed | 13.48% | +0.03 pp | 0.0712 | 475.4 | 364.26 | clean (identical) |
| BnB FP4 [14] | 13.91% | +0.46 pp | 0.0504 | 448.9 | 364.26 | clean |
| BnB NF4 [14] | 13.53% | +0.08 pp | 0.0511 | 448.9 | 364.26 | clean |
| INT8 percentile99.9 | 15.65% | +2.20 pp | 0.0560 | 836.7 | 728.51 | clean |
| FP8 percentile99.9 | 15.71% | +2.26 pp | 0.0570 | 836.7 | 728.51 | clean |
| INT4 percentile99.9 | 15.90% | +2.45 pp | 0.0555 | 836.7 | 364.26 | clean |
| FP4 percentile99.9 | 18.45% | +5.00 pp | 0.0732 | 836.7 | 364.26 | clean |

#### Results: Whisper Medium (Multilingual) (14 methods)

| Method | WER | Delta vs FP16 | RTF | Actual (MB) | Theoretical (MB) | Status |
|---|---|---|---|---|---|---|
| FP16 baseline | 13.79% | -- | 0.0477 | 1456.9 | 1457.02 | -- |
| INT8 naive | 13.45% | -0.34 pp | 0.0542 | 836.7 | 728.51 | clean, beats FP16 |
| FP8 naive | 14.17% | +0.38 pp | 0.0551 | 836.7 | 728.51 | clean |
| BnB INT8 [14][13] | 13.63% | -0.16 pp | 0.0829 | 784.9 | 728.51 | clean, beats FP16 |
| INT4 naive | 29.33% | +15.54 pp | 0.0814 | 836.7 | 364.26 | collapsed |
| INT4 packed | 29.33% | +15.54 pp | 0.0932 | 475.4 | 364.26 | collapsed (identical) |
| FP4 naive | 16.85% | +3.06 pp | 0.0772 | 836.7 | 364.26 | degraded |
| FP4 packed | 16.85% | +3.06 pp | 0.0829 | 475.4 | 364.26 | degraded (identical) |
| BnB FP4 [14] | 13.27% | -0.52 pp | 0.0509 | 448.9 | 364.26 | clean, beats FP16 |
| BnB NF4 [14] | 13.53% | -0.26 pp | 0.0533 | 448.9 | 364.26 | clean, beats FP16 |
| INT8 percentile99.9 | 104.76% | +90.97 pp | 0.1753 | 836.7 | 728.51 | total breakdown |
| FP8 percentile99.9 | 108.72% | +94.93 pp | 0.1822 | 836.7 | 728.51 | total breakdown |
| INT4 percentile99.9 | 97.12% | +83.33 pp | 0.1640 | 836.7 | 364.26 | total breakdown |
| FP4 percentile99.9 | 106.73% | +92.94 pp | 0.2172 | 836.7 | 364.26 | total breakdown |

Manual inspection of the INT8-percentile prediction file confirmed 93.5% of
the 3,972 test chunks showed mismatches, with prediction lengths running to
4,310 characters -- the same repetition-loop generation pathology documented
on the Small models, not a distinct failure mode. Note the sharp RTF jump
on all four percentile methods here (0.16-0.22) versus every clean method
on this model (0.05-0.09), consistent with the same collapse-driven
generation-length increase documented elsewhere in this study.

#### Results: Whisper Large-v3 (14 methods)

No English-only variant of Large-v3 exists (OpenAI never released a
`large-v3.en` checkpoint), so this is evaluated as a single multilingual
model rather than an EN/ML pair.

| Method | WER | Delta vs FP16 | RTF | Actual (MB) | Theoretical (MB) | Status |
|---|---|---|---|---|---|---|
| FP16 baseline | 13.17% | -- | 0.0667 | 2944.0 | 2943.99 | -- |
| INT8 naive | 13.20% | +0.03 pp | 0.0870 | 1609.1 | 1472.00 | clean |
| FP8 naive | 12.90% | -0.27 pp | 0.0879 | 1609.1 | 1472.00 | clean, beats FP16 |
| BnB INT8 [14][13] | 13.20% | +0.03 pp | 0.1174 | 1544.0 | 1472.00 | clean |
| INT4 naive | 657.04% | +643.87 pp | 0.5725 | 1609.1 | 736.00 | catastrophic |
| INT4 packed | 657.04% | +643.87 pp | 0.7457 | 877.5 | 736.00 | catastrophic (identical) |
| FP4 naive | 14.25% | +1.08 pp | 0.1477 | 1609.1 | 736.00 | clean |
| FP4 packed | 14.25% | +1.08 pp | 0.1621 | 877.5 | 736.00 | clean (identical) |
| BnB FP4 [14] | 13.06% | -0.11 pp | 0.0737 | 844.0 | 736.00 | clean, beats FP16 |
| BnB NF4 [14] | 12.65% | -0.52 pp | 0.0755 | 844.0 | 736.00 | clean, beats FP16 |
| INT8 percentile99.9 | 12.78% | -0.39 pp | 0.0851 | 1609.1 | 1472.00 | clean, beats FP16 |
| FP8 percentile99.9 | 12.79% | -0.38 pp | 0.0892 | 1609.1 | 1472.00 | clean, beats FP16 |
| INT4 percentile99.9 | 18.87% | +5.70 pp | 0.0932 | 1609.1 | 736.00 | clean |
| FP4 percentile99.9 | 12.54% | -0.63 pp | 0.1358 | 1609.1 | 736.00 | clean, best result |

Twelve of the fourteen methods stayed clean, and six of those beat the
FP16 baseline outright. The only failures are INT4 naive and its packed
equivalent, both collapsing to an identical 657.04% WER -- the single worst
result across the entire ten-model study, and by far the largest RTF in
the study (0.57-0.75, roughly 7-11x every other method on this model).
Manual inspection of the INT4 naive prediction file confirmed 3,934 of
3,972 chunks (99.05%) showed mismatches, with prediction lengths running to
7,490 characters, the most severe repetition-loop signature observed in
the study; the `int4_packed` run took 24 hours 41 minutes to complete
(versus roughly 2.2-4.9 hours for clean runs), the longest single run
recorded.

##### Verification that the INT4-naive failure on Large-v3 is a genuine
##### quantization result and not a script bug

Because 657.04% is by far the most extreme number in the study, it is
reported here alongside the specific checks performed to rule out an
implementation error before treating it as a finding rather than a defect:

1. **The same code path is used for every model and every naive-quantization
   run.** `quantize_model()`, `per_channel_scale()`, and `lut_quantize()`
   take only `(model, method)` and contain no `args.model_id` or other
   model-conditional branching (verified directly by grepping the script for
   every `args.model_id` reference and confirming none fall inside the
   quantization functions -- see Evaluation Protocol above). The INT4-naive
   code path that produces 14.10% (clean) on Medium.en and 29.33% on Medium
   (ML) is line-for-line the same code path that produces 657.04% on
   Large-v3. Nothing in the quantization logic is Large-v3-specific.

2. **Two independent implementations of INT4 naive quantization agree
   exactly.** `int4_naive` (lookup-table-based storage, 1,609.1MB) and
   `int4_packed` (true nibble-packed storage, 877.5MB) are separate code
   paths -- one dequantizes via a lookup table, the other via bitwise nibble
   unpacking (`pack_nibbles`/`unpack_nibbles`) -- yet both produced
   identical WER to two decimal places (657.04% each) and, on manual
   inspection, the same prediction lengths and mismatch pattern. Two
   differently-implemented quantization paths reproducing an identical,
   highly unusual result independently is strong evidence the result
   reflects the underlying model weights and INT4 grid, not a bug specific
   to either implementation.

3. **The failure mode is qualitatively identical to failures already
   established as genuine on other models.** The prediction file shows the
   same repetition-loop pathology (a single phrase repeated dozens of times
   until `max_new_tokens` is reached) documented and manually verified on
   Small.en, Small (ML), and Medium (ML) at their respective collapse
   points. It is not a crash, an empty output, garbled tokens, or any other
   signature that would suggest a numerical error (such as an overflow) is
   unique to Large-v3's architecture; it is the same generation-level
   failure mode observed at smaller scales under different quantization
   settings, just triggered here by a different configuration (naive INT4
   rather than percentile clipping).

4. **The run's wall-clock time is independently consistent with genuine
   model-level collapse, not a stalled or hung process.** The run completed
   normally (3,972 of 3,972 chunks processed, `calculate_wer.py` cross-check
   matched the inline WER) in 24 hours 41 minutes, an order of magnitude
   longer than any clean run (2.2-4.9 hours) but proportionate to the
   degree of repetition observed in the predictions (chunks looping toward
   `max_new_tokens` cost roughly proportionally more generation steps),
   and directly reflected in the RTF column above (0.57-0.75 for the
   collapsed runs versus 0.07-0.16 for every clean method on this model).
   This is the expected signature of a model generating very long,
   repetitive output, not of the run failing to progress.

5. **The result sits at the extreme end of an otherwise smooth, explicable
   trend, rather than appearing in isolation.** As detailed in Finding 6,
   INT4 naive's failure is the most severe point on a consistent
   naive-versus-percentile reversal that holds across every bit-width and
   grid type tested on this model. A script bug specific to one method-model
   combination would not be expected to sit on such a consistent trend line.

Taken together, these checks support treating 657.04% as a genuine, if
extreme, quantization outcome specific to combining Large-v3's scale with
naive INT4 absmax quantization, rather than as a defect in the evaluation
pipeline.

**Why this happens.** Naive absmax quantization sets its per-channel scale
from the single most extreme weight value in that channel, then divides the
INT4 grid's 15 available levels across the full range implied by that
extreme value. Prior work on outlier-aware quantization (Dettmers et al.,
2022, LLM.int8() [13]) established that transformer language models develop
a small number of disproportionately large-magnitude "outlier" weights, and
that these outliers grow more prominent as model scale increases -- this is
the entire motivation for `bitsandbytes`' explicit outlier-isolation design
in its own INT8 implementation. At 1,550M parameters, Large-v3 is
substantially larger than any Small/Medium model in this study, and if even
one weight in a channel is a severe outlier, naive absmax stretches that
channel's entire quantization step size to accommodate it. With only 15
levels available at INT4, this leaves almost no resolution for the
remaining, typical-magnitude weights in that channel -- they collapse
toward one or two of the 15 levels near zero, destroying most of the useful
signal those weights carried. Percentile clipping at the 99.9th percentile
avoids this by deliberately excluding the most extreme 0.1% of values when
computing the scale, so the remaining weights retain full 15-level
resolution at the cost of clipping (and thus corrupting) only the rare
outliers themselves -- consistent with why INT4-percentile stays clean
(18.87%) on the same model where INT4-naive collapses. This mechanism is
discussed further in Finding 6 below. It remains a well-motivated
hypothesis grounded in established quantization literature rather than a
mechanism directly confirmed for this specific model, since it has not been
verified by inspecting Large-v3's actual weight-distribution statistics
(for example, per-channel outlier magnitude or kurtosis).

#### Results: Whisper Large-v2 (14 methods)

Evaluated as a follow-up to Large-v3 specifically to test whether Finding
6's naive-versus-percentile reversal is a property of the ~1,550M-parameter
scale in general, or specific to the Large-v3 checkpoint. Large-v2 is the
same architecture and parameter count as Large-v3, differing mainly in
training data and recipe refinements between the two OpenAI releases.

| Method | WER | Delta vs FP16 | RTF | Actual (MB) | Theoretical (MB) | Status |
|---|---|---|---|---|---|---|
| FP16 baseline | 13.26% | -- | 0.0678 | 2943.6 | 2943.99 | -- |
| INT8 naive | 13.31% | +0.05 pp | 0.0892 | 1608.7 | 1472.00 | clean |
| FP8 naive | 13.80% | +0.54 pp | 0.0903 | 1608.7 | 1472.00 | clean |
| BnB INT8 [14][13] | 13.39% | +0.13 pp | 0.1155 | 1543.6 | 1472.00 | clean |
| INT4 naive | 18.62% | +5.36 pp | 0.1101 | 1608.7 | 736.00 | degraded, not collapsed |
| INT4 packed | 18.62% | +5.36 pp | 0.1444 | 877.1 | 736.00 | degraded, not collapsed (identical) |
| FP4 naive | 14.43% | +1.17 pp | 0.1376 | 1608.8 | 736.00 | clean |
| FP4 packed | 14.43% | +1.17 pp | 0.1545 | 877.2 | 736.00 | clean (identical) |
| BnB FP4 [14] | 13.67% | +0.41 pp | 0.0741 | 843.6 | 736.00 | clean |
| BnB NF4 [14] | 13.58% | +0.32 pp | 0.0772 | 843.6 | 736.00 | clean |
| INT8 percentile99.9 | 14.46% | +1.20 pp | 0.0950 | 1608.7 | 1472.00 | clean |
| FP8 percentile99.9 | 14.26% | +1.00 pp | 0.0971 | 1608.7 | 1472.00 | clean |
| INT4 percentile99.9 | 14.43% | +1.17 pp | 0.0946 | 1608.7 | 736.00 | clean |
| FP4 percentile99.9 | 15.20% | +1.94 pp | 0.1484 | 1608.8 | 736.00 | clean |

No catastrophic collapse occurs anywhere in the Large-v2 sweep. The worst
result, INT4 naive (and its packed equivalent, identical at 18.62%), is a
real but moderate cost, nowhere near Large-v3's 657.04% at the same
setting, and every RTF in this table stays in a normal 0.07-0.15 range
with no extreme runtime blowup of the kind seen on Large-v3's collapsed
runs.

At three of the four bit-width/grid combinations tested, Large-v2 follows
the "normal" pattern seen on every model except Large-v3 -- naive beats
percentile clipping (INT8: 13.31% vs 14.46%; FP8: 13.80% vs 14.26%; FP4:
14.43% vs 15.20%). At the fourth combination, INT4, the ordering reverses
exactly as it did on Large-v3: naive (18.62%) is worse than percentile
clipping (14.43%). The reversal on Large-v2 is real but far milder than on
Large-v3 -- a 4.19 percentage-point gap at INT4, compared to Large-v3's
638.17 percentage-point gap at the identical setting.

#### Key Findings

##### Finding 1 (headline result): quantization stability at the
##### 769M-parameter scale is not a function of capacity alone -- it is the
##### interaction of sufficient capacity AND English-only training

An initial hypothesis, based on the first three models evaluated (both
Small variants and Medium.en), was that a simple capacity threshold around
769M parameters explained why percentile-clipped quantization collapsed
into repetition-loop hallucination on Small models but stayed clean on
Medium.en. Testing Medium (Multilingual) -- the same 769M-parameter
architecture as Medium.en, differing only in training data -- disproves
that simpler hypothesis: Medium (ML) collapses just as severely as either
Small model under percentile clipping at every bit-width tested, and even
under aggressive naive 4-bit quantization where Medium.en stays essentially
lossless.

| Model | Params | Language | INT8 pct | FP8 pct | FP4 pct | INT4 pct | INT4 naive |
|---|---|---|---|---|---|---|---|
| Small.en | 244M | EN | 54.61% | 55.56% | 71.15% | 115.72% | 56.65% |
| Small (ML) | 244M | ML | 68.63% | 73.06% | 107.76% | 189.11% | 37.55% |
| Medium.en | 769M | EN | 15.65% | 15.71% | 18.45% | 15.90% | 14.10% |
| Medium (ML) | 769M | ML | 104.76% | 108.72% | 106.73% | 97.12% | 29.33% |

Medium.en is the only 769M/244M configuration in the study that remains
clean across every method tested, including the most aggressive combined
setting (4-bit plus percentile clipping). Medium (ML), despite identical
parameter count, collapses to total breakdown (WER exceeding 100%) at all
four percentile-clipped bit-widths tested, and shows real degradation even
under naive INT4 (29.33% WER, +15.54 pp) where Medium.en costs only +0.65
pp. Collapsed runs on Medium (ML) also took markedly longer to evaluate
(RTF 0.16-0.22 versus 0.05-0.08 for Medium.en's clean runs at the same
settings), and manual inspection of the INT8-percentile prediction file
confirmed 93.5% of chunks showed mismatches with prediction lengths
running to 4,310 characters -- matching the repetition-loop pathology
documented on the Small models (92.9-96.6% mismatch rates there).

The conclusion, restricted to the 244M-769M range where clean EN/ML pairs
exist: model capacity alone does not predict quantization robustness at
this scale. Robustness instead depends on the interaction between capacity
and training specialization -- English-only training at 769M provides a
stability margin that neither a smaller English-only model nor a larger
(same-size) multilingual model provides on its own. Grid type (INT vs FP)
remains irrelevant to whether collapse occurs within this range: on every
model tested, the four percentile-clipped bit-widths land within a
relatively narrow band of each other regardless of collapse severity (a
2.26 pp spread across all four grids/bit-widths on Medium.en; a 6.60 pp
spread on Medium (ML)), while the EN-vs-ML gap on the identical grid can be
enormous (Medium.en 15.65% vs Medium (ML) 104.76% at INT8-percentile, an
89.11 percentage-point difference). This is the central thesis contribution
of the vanilla-model PTQ study. It is scoped explicitly to the 244M-769M
range: Finding 7 shows the pattern does not extend cleanly down to Tiny and
Base scale, and Finding 6 shows a related but distinct outlier-driven
mechanism dominates at the ~1,550M Large scale instead.

A plausible (not directly confirmed) mechanism: multilingual models must
route decoding across roughly 99 languages through a shared vocabulary and
embedding space, and prior work on outlier-aware quantization (Dettmers et
al., 2022, LLM.int8() [13]) has shown that a small number of large-magnitude
weights carry disproportionate importance in transformer language models,
motivating the explicit outlier-isolation scheme in `bitsandbytes`' INT8
implementation. Percentile clipping at 99.9% specifically removes exactly
these extreme-magnitude weights. If multilingual training concentrates more
of its critical signal into such outlier weights than English-only training
does, that would explain why percentile clipping is catastrophic for both
multilingual models at this scale, while English-only models degrade more
gracefully. Confirming this mechanism directly would require
weight-distribution analysis beyond what this PTQ sweep alone demonstrates,
and is noted here as a direction for further investigation rather than an
established result.

##### Finding 2: grid shape (integer vs float) provides partial protection
##### against collapse at naive 4-bit quantization on fragile models in the
##### 244M-769M range, though this protection is not universal at smaller
##### scales (see Finding 7)

At naive 4-bit quantization, INT4 (evenly-spaced integer grid) collapses
more severely than FP4 (E2M1 floating-point grid, wider dynamic range,
non-uniform spacing) on every 244M-769M model that shows any fragility:

| Model | INT4 naive | FP4 naive | Protection gap |
|---|---|---|---|
| Small.en | 56.65% | 19.28% | 37.37 pp |
| Small (ML) | 37.55% | 19.47% | 18.08 pp |
| Medium.en | 14.10% | 13.48% | 0.62 pp |
| Medium (ML) | 29.33% | 16.85% | 12.48 pp |

The protection gap scales with how fragile the underlying model already is
(largest on Small.en, near-zero on the uniquely stable Medium.en,
intermediate on Small ML and Medium ML), regardless of whether that
fragility comes from small scale or from multilingual training within this
range -- FP4's grid shape is a general-purpose mitigation here, not one
specific to a particular cause of instability. Under combined
4-bit-plus-clipping stress, this protection is inconsistent across models:
FP4-percentile is clearly less severe than INT4-percentile on both Small
models; the two are nearly tied on Medium (ML); and on Medium.en the
pattern reverses outright, with FP4-percentile (18.45%) worse than
INT4-percentile (15.90%). As Finding 7 shows, this grid-shape protection
also fails to hold at the smallest scales tested (Tiny.en, 39M parameters):
FP4 naive collapses there too (76.21%), so the protection documented in
this Finding is specific to the 244M-769M range rather than universal
across all model sizes.

##### Finding 3: true bit-packing preserves WER exactly relative to
##### lookup-table quantization on every model tested, without exception

`fp4_packed` (true nibble packing, 0.5 bytes/weight) produced WER identical
to `fp4_naive` (lookup-table based) on every model where both were tested,
across the full size range: 76.21% on Tiny.en, 120.19% on Tiny (ML), 31.18%
on Base.en, 113.41% on Base (ML), 19.28% on Small.en, 13.48% on Medium.en,
16.85% on Medium (ML), 14.25% on Large-v3, and 14.43% on Large-v2.
Likewise, `int4_packed` matched `int4_naive` exactly on every model tested
(for example, 657.04% on Large-v3 and 210.67% on Tiny.en), including
reproducing collapse and total-breakdown behavior wherever present. The
packed variants also consistently achieve actual sizes much closer to the
theoretical bit-width minimum than the LUT-based naive/percentile methods
do (for example, on Small.en, INT4 naive stores at 310.6MB actual against
a 115.25MB theoretical minimum, while INT4 packed achieves 197.0MB --
closer to, though still somewhat above, the theoretical figure due to
residual per-channel scale and lookup-table overhead). This confirms the
nibble-packing implementation (`pack_nibbles`/`unpack_nibbles`) is
numerically correct across the entire ten-model, 40x parameter-count range
tested -- it changes only the storage representation, not the dequantized
values used in the forward pass -- and demonstrates that the entire gap
between naive/packed quantization and `bitsandbytes`' equivalents (see
Finding 4) is attributable to `bitsandbytes`' calibration and per-block
scaling strategy, not to the bit budget or packing format itself. This is
the most consistently confirmed result in the study, holding without a
single exception across all ten models.

##### Finding 4 (stated as a genuine negative result): BnB FP4 vs NF4
##### preference does not follow a predictable pattern by model size or
##### language coverage

`bitsandbytes` FP4 [14] and NF4 [14] were compared across all ten vanilla
models:

| Model | BnB FP4 | BnB NF4 | Winner |
|---|---|---|---|
| Tiny.en | 25.95% | 22.98% | NF4 |
| Tiny (ML) | 61.20% | 39.74% | NF4 |
| Base.en | 21.11% | 18.16% | NF4 |
| Base (ML) | 26.19% | 23.97% | NF4 |
| Small.en | 14.52% | 15.06% | FP4 |
| Small (ML) | 16.34% | 14.53% | NF4 |
| Medium.en | 13.91% | 13.53% | NF4 |
| Medium (ML) | 13.27% | 13.53% | FP4 |
| Large-v3 | 13.06% | 12.65% | NF4 |
| Large-v2 | 13.67% | 13.58% | NF4 |

NF4 wins on eight of the ten models, with FP4 winning only on Small.en and
Medium (ML). No consistent pattern emerges by language (English-only models
split FP4 and NF4 as winners) or by model size (multilingual models split
across both winners at different sizes). All four of the smallest models
(Tiny.en, Tiny ML, Base.en, Base ML) favor NF4 by a wide margin, which
might suggest a size-based rule at the low end, except that this pattern
does not hold at Small or Medium: Small.en and Medium (ML) both favor FP4,
breaking any monotonic size-based story. The honest conclusion is that
FP4-versus-NF4 preference on vanilla Whisper models depends on some other
property of each specific checkpoint's weight distribution not fully
captured by model size or language coverage, though there may be a weak
tendency for very small models to favor NF4 specifically that would benefit
from testing on more checkpoints at that scale before treating it as
established. This is reported as a genuine inconclusive finding rather than
forced into a stronger narrative than the complete data supports.
Regardless of which grid wins on a given model, both `bitsandbytes` 4-bit
variants substantially outperform the custom naive/packed FP4
implementation at every model scale (see Finding 3), confirming
`bitsandbytes`' double-quantization and per-block calibration [14]
materially improve on naive absmax-based 4-bit quantization independent of
which grid is used.

##### Finding 5 (corrected): whether any quantization method beats the FP16
##### baseline outright varies by model without a clean rule, and is not
##### simply a function of model size

An earlier informal summary made mid-study incorrectly stated that neither
Tiny.en nor Tiny (ML) had any method beat their FP16 baseline. This was
wrong for Tiny.en specifically: three separate methods there beat FP16 by a
real margin (FP8 naive at -0.76 pp, INT8 naive at -0.54 pp, and BnB INT8 at
-0.43 pp). The corrected picture across all ten models:

| Model | Best method | Margin vs FP16 | Beats FP16? |
|---|---|---|---|
| Tiny.en | FP8 naive | -0.76 pp | yes |
| Tiny (ML) | BnB INT8 | +0.11 pp | no (closest, still worse) |
| Base.en | BnB INT8 | -0.18 pp | yes |
| Base (ML) | BnB INT8 | -0.83 pp | yes |
| Small.en | BnB INT8 | -0.06 pp | yes |
| Small (ML) | INT8 naive | +0.27 pp | no (closest, still worse) |
| Medium.en | FP4 naive | +0.03 pp | no (closest, still worse) |
| Medium (ML) | BnB FP4 | -0.52 pp | yes |
| Large-v3 | FP4 percentile99.9 | -0.63 pp | yes |
| Large-v2 | INT8 naive | +0.05 pp | no (closest, still worse) |

Six of the ten models have at least one method that beats FP16 outright;
four do not. Restricting to the four models with a genuine English-only
versus multilingual pair at the same architecture (Tiny, Base, Small,
Medium), the English-only variant beats FP16 in three of four cases (Tiny,
Base, Small) while the multilingual variant beats FP16 in only one of four
(Medium). This is a mild directional tendency for English-only models to
more often have some quantization method that outright improves on FP16,
but the sample is small (four pairs) and Medium's result runs the opposite
direction from Tiny, Base, and Small, so this is reported as a weak
tendency rather than a firm rule. Medium (ML)'s cluster of four methods
beating FP16 simultaneously, all within a tight 0.36 percentage-point band
(BnB FP4, naive INT8, BnB NF4, BnB INT8, see the Medium (ML) results table),
coincides with that model also showing the largest gap to its own paper
zero-shot reference among the four Small/Medium models (+0.89 pp),
suggesting at least part of this effect may reflect headroom in the FP16
baseline evaluation itself on that specific model, rather than a genuine
quantization-driven accuracy improvement. This is noted as a plausible
partial explanation rather than a settled conclusion, and does not obviously
extend to the other five models that beat FP16.

##### Finding 6 (final form, refined twice as Large-v2 data arrived): outlier
##### severity behaves as a continuum across the two Large checkpoints, with
##### Large-v3 possessing it far more severely than Large-v2 at every grid
##### and Large-v2 showing the same effect only at the single coarsest grid

On every 244M-769M model, naive (unclipped absmax) quantization was
consistently safer than percentile clipping at matched bit-width: naive
stayed clean while percentile-clipped configurations ranged from mildly
costly (Medium.en) to catastrophic (Small.en, Small (ML), Medium (ML)).
Large-v3 inverts this pattern completely and symmetrically across every
bit-width and grid type tested:

| Bit-width | Grid | Naive WER | Percentile WER | Percentile advantage |
|---|---|---|---|---|
| 8-bit | INT | 13.20% | 12.78% | 0.42 pp |
| 8-bit | FP | 12.90% | 12.79% | 0.11 pp |
| 4-bit | FP | 14.25% | 12.54% | 1.71 pp |
| 4-bit | INT | 657.04% | 18.87% | 638.17 pp |

Percentile clipping wins at every single combination on Large-v3, with the
margin growing sharply as precision drops. Because the reversal holds for
both integer and floating-point grids, it cannot be explained as a
grid-type artifact.

The full Large-v2 sweep, evaluated specifically to test whether this
reversal is a property of the shared ~1,550M-parameter architecture or
specific to the Large-v3 checkpoint, gives a more precise answer than
either simple alternative:

| Model | Grid | Naive WER | Percentile WER | Winner | Gap |
|---|---|---|---|---|---|
| Large-v3 | INT8 | 13.20% | 12.78% | percentile | 0.42 pp |
| Large-v2 | INT8 | 13.31% | 14.46% | naive | 1.15 pp |
| Large-v3 | FP8 | 12.90% | 12.79% | percentile | 0.11 pp |
| Large-v2 | FP8 | 13.80% | 14.26% | naive | 0.46 pp |
| Large-v3 | FP4 | 14.25% | 12.54% | percentile | 1.71 pp |
| Large-v2 | FP4 | 14.43% | 15.20% | naive | 0.77 pp |
| Large-v3 | INT4 | 657.04% | 18.87% | percentile | 638.17 pp |
| Large-v2 | INT4 | 18.62% | 14.43% | percentile | 4.19 pp |

Large-v2 follows the "normal" naive-safer pattern at INT8, FP8, and FP4.
At INT4, however, Large-v2 also reverses: naive quantization (18.62%) is
worse than percentile clipping (14.43%), the same direction as Large-v3's
reversal at the identical setting, just far milder in magnitude (a 4.19
percentage-point gap rather than 638.17). Critically, INT4 naive on
Large-v2 degrades to a real but moderate 18.62% WER rather than collapsing
catastrophically, so this is a much gentler version of the same phenomenon,
not a second unrelated failure.

An earlier version of this finding, based on incomplete Large-v2 data (only
INT8 and FP8 tested at the time), concluded the reversal was specific to
the Large-v3 checkpoint and absent from Large-v2 entirely. The completed
INT4 result shows this was too strong a conclusion: Large-v2 exhibits the
same directional effect, just confined to the single coarsest grid tested,
where naive absmax quantization has the least resolution to spare. The
most consistent interpretation across both checkpoints is that outlier
weight magnitude -- the same mechanism discussed in the Large-v3 results
section above -- behaves as a continuum rather than a binary property.
Large-v3 appears to possess substantially more severe outliers than
Large-v2, severe enough that naive quantization's outlier-driven distortion
outweighs its usual advantage at every bit-width tested, including 8-bit.
Large-v2 appears to possess milder outliers, sufficient to tip the balance
only at INT4, the grid with the least resolution to absorb the distortion.
Grid shape continues to determine how severely naive quantization suffers
once the balance tips, consistent with Finding 2: INT4's uniform, narrow
grid turns Large-v3's severe outliers into total collapse and Large-v2's
milder outliers into a moderate cost, while FP4's wider, non-uniform grid
keeps Large-v3's naive-quantization cost merely moderate and does not tip
the balance for Large-v2 at all.

Notably, as Finding 8 details, this same directional reversal (naive worse
than percentile at INT4) also appears in isolation on Base.en, a model
roughly 20 times smaller than the two Large checkpoints -- suggesting the
underlying outlier-driven mechanism is not exclusive to very large models,
even though it is far more prevalent and severe there.

A plausible mechanism (detailed in the Large-v3 results section above)
extends the same outlier-weight literature cited in Finding 1: naive
absmax quantization's scale is set by each channel's single most extreme
weight, and prior work on outlier-aware quantization (Dettmers et al.,
2022, LLM.int8() [13]) shows outlier weight magnitude can grow with model
scale in transformer language models generally. The Large-v2/Large-v3
comparison suggests this magnitude is not simply a function of parameter
count, since the two checkpoints share an identical architecture and
parameter count yet show sharply different degrees of the effect --
something about Large-v3's specific training data or recipe appears to
have produced more severe outliers than Large-v2's. This remains an open
question for further investigation (for example, direct comparison of
per-channel outlier magnitude or kurtosis between the two checkpoints), and
the mechanism is reported here as a hypothesis consistent with the observed
continuum rather than a confirmed explanation.

This complicates rather than contradicts the mechanism proposed for Finding
1: Medium (ML)'s failure mode is percentile clipping *removing* outlier
signal that a multilingual model's cross-lingual routing apparently
depends on, while the Large models' failure mode is naive quantization
being *warped* by outlier magnitude whose severity varies by checkpoint.
These appear to be two distinct, checkpoint-and-scale-dependent
outlier-related failure modes rather than a single universal rule, and
distinguishing them with confidence would require direct weight-distribution
analysis beyond what this PTQ sweep alone demonstrates.

##### Finding 7: naive INT4 quantization severity does not decrease
##### monotonically with model size at the smallest scales, breaking the
##### intuitive expectation that bigger models are always more robust

Comparing naive INT4 quantization across the four smallest English-only
models plus Medium.en:

| Model | Params | INT4 naive WER |
|---|---|---|
| Tiny.en | 39M | 210.67% |
| Base.en | 74M | 518.42% |
| Small.en | 244M | 56.65% |
| Medium.en | 769M | 14.10% |

Base.en, despite having nearly twice as many parameters as Tiny.en,
produces a substantially *worse* INT4-naive result (518.42% versus
210.67%) -- the single worst naive-4-bit result of any English-only model
in the study. Only once parameter count reaches Small.en (244M) does the
expected pattern of improving robustness with scale resume, continuing
cleanly through Medium.en (769M). The same non-monotonicity appears on the
multilingual side, though less dramatically: Tiny (ML) INT4 naive is
79.93%, Base (ML) is 134.47% (worse despite being larger), and Small (ML)
drops back down to 37.55%.

This result is consistent with the broader theme running through Findings
4 and 6: raw parameter count is not, by itself, a reliable predictor of
quantization behavior. Whatever combination of weight-distribution
properties determines a given checkpoint's naive-4-bit robustness appears
to vary in a checkpoint-specific way that a monotonic capacity-based model
cannot capture, at least at the smallest end of the Whisper family, where
architectural changes between Tiny/Base/Small (differing numbers of layers
and hidden dimensions, not just uniform scaling) may plausibly interact
with outlier formation in ways this study did not directly investigate.

##### Finding 8: the naive-worse-than-percentile reversal documented on the
##### Large models (Finding 6) also appears, in isolated form, at a much
##### smaller scale

Among the four smallest models, exactly one INT4 comparison reverses the
usual naive-safer ordering: on Base.en, INT4 naive (518.42%) is worse than
INT4 percentile clipping (396.04%), the same direction as the Large-v2/v3
reversal, though the underlying WER values themselves are far higher (both
in breakdown territory, unlike Large-v2's comparatively mild 18.62% vs
14.43%). Every other INT4 naive-versus-percentile comparison among the
four smallest models follows the normal pattern (naive better than
percentile): Tiny.en (210.67% vs 574.30%), Tiny (ML) (79.93% vs 380.78%),
and Base (ML) (134.47% vs 250.55%) all show naive winning by a wide margin.

This isolated appearance on a single small model, rather than consistently
across all four, reinforces the checkpoint-specific framing established in
Finding 6 rather than suggesting a broader small-model version of the same
rule: the reversal does not track model size, language coverage, or any
other variable tested here in a way that would let it be predicted in
advance. It is best understood as further evidence that the underlying
outlier-driven mechanism proposed in Finding 6 can occur at essentially any
scale in this model family, given the right (still not fully characterized)
combination of checkpoint-specific weight properties, rather than being an
exclusively large-model phenomenon.

##### Finding 9 (reported as unresolved): an exact-100.00% WER pattern
##### appears inconsistently across the four smallest models and does not
##### resolve into a clear rule

Several ultra-low-bit configurations (FP1, FP2, INT1, INT2, always in
matched naive/percentile pairs) produced a WER of exactly 100.00% on one or
more of the four smallest models, rather than the very high but non-round
percentages typical of other collapsed configurations elsewhere in the
study:

| Model | Configs at exactly 100.00% |
|---|---|
| Tiny.en | FP1 naive, FP1 percentile99.9, INT1 naive, INT1 percentile99.9 (all four) |
| Tiny (ML) | FP1 naive, FP1 percentile99.9 only (INT1 lands at 396.17%, not 100%) |
| Base.en | none (FP1 lands at 919.35%, INT1 at 893.03%) |
| Base (ML) | FP1 naive, FP1 percentile99.9, FP2 naive, FP2 percentile99.9 (four configs), and INT2 percentile99.9 lands close (100.09%) though not exact, on Tiny (ML) |

No consistent rule explains this pattern. FP1 hits exactly 100.00% on
three of the four models (all except Base.en); FP2 does so only once (Base
(ML)); INT1 does so only once (Tiny.en), and INT2 never does exactly,
though it comes very close once (Tiny (ML) percentile, 100.09%). An exact
100.00% WER is most plausibly explained by a specific degenerate output
pattern -- for example, empty or near-empty predictions across most chunks,
which under certain reference/hypothesis length ratios can produce a WER of
precisely 1.0 -- but this has not been confirmed by manually inspecting the
relevant prediction files, which was deferred during the study and not
completed. Given the inconsistency across models and the absence of direct
verification, this is reported honestly as an unresolved, model-specific
curiosity rather than a mechanistic finding, and any future work extending
this study should prioritize the deferred prediction-file inspection before
drawing conclusions about it.

---

### ✅ Week 7 | Tiny-Scale Extension: Self-Fine-Tuned tiny.en / base.en

**Motivation:** Weeks 7-9 covered Small-EN, Medium-EN, and Small-multilingual - all externally fine-tuned checkpoints (Attia et al.). No comparably-documented, ungated, MyST-filtering-consistent checkpoint existed for tiny.en or base.en. The one public option (`SatwikDutta/kid-whisper-tiny-en-myst`) is gated, has an undocumented model card, and was trained on a different MyST filtering scheme (Dutta et al.'s own A/B/C/D versions, not this study's `preprocess_myst.py` pipeline) - using it directly would introduce a training-data confound on top of the model-size variable this extension is meant to isolate.

**Approach:** fine-tuned `openai/whisper-tiny.en` and `openai/whisper-base.en` ourselves, on the exact same `data/filtered/train` (57,687 utterances) and `data/filtered/dev` (9,017 utterances) already validated in Chapter 2. Script: `26_finetune_whisper.py`. Recipe: LR 1e-5, effective batch 64 (16 × grad_accum 4), early stopping patience 5 on dev WER - matching Attia et al.'s reported hyperparameters where documented. Checkpoints published: `lokeshkumar79/kid-whisper-tiny-en-myst-ours` and `lokeshkumar79/kid-whisper-base-en-myst-ours`.

**Honest asymmetry, stated plainly:** Small-EN/Medium-EN/Small-multilingual are externally-trained; tiny-EN/base-EN (this section) are self-trained. Smaller, more defensible confound than mixing in an external checkpoint with an unknown/different data version, but a real one worth naming in the methodology section.

**Two non-interchangeable WER numbers, per the script's own design discipline:** training-time dev WER (early-stopping metric only, on individual non-concatenated dev utterances) vs. the final reportable baseline (full corrected protocol against `data/concatenated/test`, identical to every other variant in this study). Only the latter is used below or anywhere else in this document.

#### Fine-Tuning Results

| Model | Params | Best Step | Training-time Dev WER | **Reportable FP16 Baseline** |
|---|---|---|---|---|
| kid-whisper-tiny-en-myst-ours | 39M | 5000 | 13.14% | **14.53%** |
| kid-whisper-base-en-myst-ours | 74M | 4500 | 10.65% | **11.91%** |

---

### ✅ Week 8-10 | PTQ for Fine-Tuned Models: Comprehensive Quantization Study

**Protocol (used consistently across every experiment in this and all subsequent sections):**
- HuggingFace `pipeline(chunk_length_s=30)`, which correctly splits and re-stitches audio chunks longer than 30 seconds rather than truncating them
- Decoding: Beam-5, batch=4
- Normalizer: `EnglishTextNormalizer`, cross-verified with `calculate_wer.py` on every run
- Test set: MyST `concatenated_test`, full 3,972 chunks
- This matches the evaluation approach used in the fine-tuned models' original papers, enabling direct comparison

#### Baseline vs Paper

| Model | Our FP16 WER | Paper WER | Reference | Gap |
|---|---|---|---|---|
| kid-whisper-small-en-myst | 9.16% | 9.11% | Attia et al. [1] | +0.05% |
| kid-whisper-medium-en-myst | 8.94% | 8.91% | Attia et al. [1] | +0.03% |
| kid-whisper-small-myst (multilingual) | 9.91% | 11.80% | Attia et al. [1] | -1.89% (beats paper's own protocol) |
| kid-whisper-tiny-en-myst-ours | 14.53% | - | not applicable (self-trained for this study) | - |
| kid-whisper-base-en-myst-ours | 11.91% | - | not applicable (self-trained for this study) | - |
| kid-whisper-tiny-en-myst (SatwikDutta) | 12.06% | 15.9% (A-test) / 11.8% (B-test)* | Dutta et al. [19] | not directly comparable* |

*Dutta et al.'s two reported numbers are measured on their own A/B filtered test-set variants, not this study's `concatenated_test` - our 12.06% is a fresh re-measurement of their published checkpoint under this study's own protocol, so no single "gap" figure is meaningful here the way it is for the Attia et al. checkpoints (same model, same test set, same protocol in both places).

#### KID-Whisper Tiny-EN-ours Complete PTQ Results (lokeshkumar79/kid-whisper-tiny-en-myst-ours)

*Protocol: HuggingFace pipeline, chunk_length_s=30, Beam-5, batch=4, EnglishTextNormalizer. all_packed (true 4-bit nibble packing) not run for this checkpoint.*

| Method | WER% | vs FP16 | Actual (MB) | Theor. (MB) | RTF |
|---|---|---|---|---|---|
| FP16 baseline | 14.53% | — | 72.0 | 72.1 | 0.0235 |
| **INT8 naive** | **14.38%** | **-0.15%** | **75.5** | **36.0** | **0.0260** |
| FP8 naive | 14.78% | +0.25% | 75.5 | 36.0 | 0.0094 |
| BnB INT8 | 14.68% | +0.15% | 56.3 | 36.0 | 0.0314 |
| INT4 naive | 611.04% | +596.51% | 75.5 | 18.0 | 0.0862 |
| FP4 naive | 30.96% | +16.43% | 75.5 | 18.0 | 0.0128 |
| BnB FP4 | 20.50% | +5.97% | 48.4 | 18.0 | 0.0093 |
| BnB NF4 | 16.60% | +2.07% | 48.4 | 18.0 | 0.0103 |
| kmeans_k16 (learned) | 331.49% | +316.96% | 58.1 | 18.0 | 0.0581 |
| kmeans_k32 (learned) | 24.88% | +10.35% | 75.5 | 22.5 | 0.0133 |
| kmeans_k256 (learned) | 15.61% | +1.08% | 75.5 | 36.0 | 0.0113 |

#### KID-Whisper Tiny-EN-Dutta Complete PTQ Results (SatwikDutta/kid-whisper-tiny-en-myst)

*Protocol: identical to Tiny-EN-ours above. This is a training-recipe comparison at matched architecture, NOT a capacity comparison - Dutta et al.'s checkpoint uses a different MyST filtering/split scheme than this study's own pipeline. `INT4 packed`/`FP4 packed` results are excluded here: the two on-disk result files for this checkpoint predate the `all_packed` dispatch-bug fix (documented in Week 11-14) and show the exact FP16-identical symptom of that bug (12.06%, +0.00% delta on both) - they were never re-run per an explicit decision to skip re-running `all_packed` for this checkpoint, so they are stale artifacts, not real packed-quantization results.*

**Source paper [19]:** Dutta et al. fine-tune tiny.en on MyST (15.9% WER; 11.8% on their filtered test set) and apply a low-rank compression to the encoder: encoder size reduced by 0.51M parameters, 1.26x faster GPU inference, and about 11% relative WER increase; on a Raspberry Pi the compressed model needs about 2 GFLOPS fewer computations and real-time factors for the two models range from 0.23 to 0.41. The results below apply post-training quantization to that checkpoint; the low-rank compression itself is not reproduced here.

| Method | WER% | vs FP16 | Actual (MB) | Theor. (MB) | RTF |
|---|---|---|---|---|---|
| **FP16 baseline** | **12.06%** | — | **72.0** | **72.1** | **0.0056** |
| INT8 naive | 12.24% | +0.18% | 75.5 | 36.0 | 0.0062 |
| FP8 naive | 12.41% | +0.35% | 75.5 | 36.0 | 0.0061 |
| BnB INT8 | 12.07% | +0.01% | 56.3 | 36.0 | 0.0101 |
| INT4 naive | 648.26% | +636.20% | 75.5 | 18.0 | 0.0323 |
| FP4 naive | 287.25% | +275.19% | 75.5 | 18.0 | 0.0308 |
| BnB FP4 | 58.82% | +46.76% | 48.4 | 18.0 | 0.0106 |
| BnB NF4 | 14.41% | +2.35% | 48.4 | 18.0 | 0.0068 |
| kmeans_k16 (learned) | 177.62% | +165.56% | 58.1 | 18.0 | 0.0281 |
| kmeans_k32 (learned) | 17.32% | +5.26% | 75.5 | 22.5 | 0.0079 |
| kmeans_k256 (learned) | 13.52% | +1.46% | 75.5 | 36.0 | 0.0079 |

#### KID-Whisper Base-EN-ours Complete PTQ Results (lokeshkumar79/kid-whisper-base-en-myst-ours)

*Protocol: identical to Tiny-EN-ours above.*

| Method | WER% | vs FP16 | Actual (MB) | Theor. (MB) | RTF |
|---|---|---|---|---|---|
| FP16 baseline | 11.91% | — | 138.4 | 138.5 | 0.0122 |
| **INT8 naive** | **11.64%** | **-0.27%** | **122.1** | **69.2** | **0.0136** |
| FP8 naive | 11.72% | -0.19% | 122.1 | 69.2 | 0.0131 |
| BnB INT8 | 11.91% | +0.00% | 96.5 | 69.2 | 0.0229 |
| INT4 naive | 578.50% | +566.59% | 122.1 | 34.6 | 0.0535 |
| FP4 naive | 42.08% | +30.17% | 122.1 | 34.6 | 0.0262 |
| BnB FP4 | 15.74% | +3.83% | 75.5 | 34.6 | 0.0134 |
| BnB NF4 | 12.82% | +0.91% | 75.5 | 34.6 | 0.0138 |
| kmeans_k16 (learned) | 357.93% | +346.02% | 88.4 | 34.6 | 0.0684 |
| kmeans_k32 (learned) | 25.62% | +13.71% | 122.1 | 43.3 | 0.0198 |
| kmeans_k256 (learned) | 12.61% | +0.70% | 122.1 | 69.2 | 0.0162 |

#### KID-Whisper Small-EN Complete PTQ Results (aadel4/kid-whisper-small-en-myst)

*Protocol: HuggingFace pipeline, chunk_length_s=30, Beam-5, batch=4, EnglishTextNormalizer*

| Method | WER% | vs FP16 | Actual (MB) | Theor. (MB) | RTF |
|---|---|---|---|---|---|
| Paper (FP16) | 9.11% | — | — | — | — |
| FP16 baseline | 9.16% | — | 461.1 | 461.0 | 0.0129 |
| INT8 naive | 9.09% | -0.07% | 310.6 | 230.5 | 0.0150 |
| **FP8 naive** | **8.99%** | **-0.17%** | **310.6** | **230.5** | **0.0153** |
| BnB INT8 | 9.01% | -0.15% | 272.1 | 230.5 | 0.0268 |
| INT4 naive | 24.81% | +15.65% | 310.6 | 115.3 | 0.0203 |
| FP4 naive | 12.33% | +3.17% | 310.6 | 115.3 | 0.0196 |
| BnB FP4 | 9.29% | +0.13% | 177.6 | 115.3 | 0.0143 |
| BnB NF4 | 9.42% | +0.26% | 177.6 | 115.3 | 0.0148 |
| kmeans_k16 (learned) | 519.50% | +510.34% | 196.6 | 115.3 | 0.1329 |
| kmeans_k32 (learned) | 124.97% | +115.81% | 310.6 | 144.1 | 0.0653 |
| kmeans_k256 (learned) | 16.01% | +6.85% | 310.7 | 230.5 | 0.0231 |

#### KID-Whisper Small-multilingual Complete PTQ Results (aadel4/kid-whisper-small-myst)

*Corrected protocol (re-run of an earlier evaluation pass under the fixed pipeline). Note: paper reports 11.80% WER for this model.*

| Method | WER% | vs FP16 | Actual (MB) | Theor. (MB) | RTF |
|---|---|---|---|---|---|
| Paper (FP16, their protocol) | 11.80% | — | — | — | — |
| FP16 baseline | 9.91% | — | 461.1 | 461.0 | 0.0212 |
| INT8 naive | 9.67% | -0.24% | 310.6 | 230.5 | 0.0232 |
| FP8 naive | 9.92% | +0.01% | 310.6 | 230.5 | 0.0231 |
| BnB INT8 | 9.74% | -0.17% | 272.1 | 230.5 | 0.0370 |
| INT4 naive | 11.38% | +1.47% | 310.6 | 115.3 | 0.0238 |
| FP4 naive | 10.12% | +0.21% | 310.6 | 115.3 | 0.0266 |
| BnB FP4 | 9.87% | -0.04% | 177.6 | 115.3 | 0.0223 |
| BnB NF4 | 9.76% | -0.15% | 177.6 | 115.3 | 0.0223 |
| kmeans_k16 (learned) | 16.20% | +6.29% | 197.0 | 115.3 | 0.0326 |
| kmeans_k32 (learned) | 10.22% | +0.31% | 310.6 | 144.1 | 0.0264 |
| **kmeans_k256 (learned)** | **9.61%** | **-0.30%** | **310.7** | **230.5** | **0.0270** |

**Small-multilingual key findings:**
- **ALL methods beat paper baseline (11.80%)** - even INT4 naive (11.38%) beats paper by 0.42%
- **Domain regularization strongest at INT8** (-0.24%): INT8 naive 9.67% best WER; multilingual vocabulary benefits most from quantization noise
- **NF4 wins over FP4 for multilingual** (9.76% vs 9.87%): Gaussian quantile grid optimal for near-Gaussian multilingual weights - opposite of EN model where FP4 wins
- **Old protocol underestimated multilingual quality** (earlier pass: 11.45% → corrected: 9.91%, 1.54% improvement from proper >30s chunk handling)
- **4-bit cliff much smaller than EN**: FP4 +0.21% vs Small-EN +3.17% (15× less severe); INT4 +1.47% vs Small-EN +15.65% (10× less severe)

#### KID-Whisper Medium-EN Complete PTQ Results (aadel4/kid-whisper-medium-en-myst)

*Protocol: HuggingFace pipeline, chunk_length_s=30, Beam-5, batch=4, EnglishTextNormalizer*

| Method | WER% | vs FP16 | Actual (MB) | Theor. (MB) | RTF |
|---|---|---|---|---|---|
| Paper (FP16) | 8.91% | — | — | — | — |
| FP16 baseline | 8.94% | — | 1456.9 | 1457.0 | 0.0321 |
| INT8 naive | 9.25% | +0.31% | 836.7 | 728.5 | 0.0380 |
| FP8 naive | 9.12% | +0.18% | 836.7 | 728.5 | 0.0381 |
| BnB INT8 | 9.18% | +0.24% | 784.9 | 728.5 | 0.0573 |
| INT4 naive | 9.20% | +0.26% | 836.7 | 364.3 | 0.0387 |
| FP4 naive | 9.22% | +0.28% | 836.7 | 364.3 | 0.0489 |
| **BnB FP4** | **8.93%** | **-0.01%** | **448.9** | **364.3** | **0.0347** |
| BnB NF4 | 9.19% | +0.25% | 448.9 | 364.3 | 0.0361 |
| kmeans_k16 (learned) | 11.60% | +2.66% | 475.4 | 364.3 | 0.0689 |
| kmeans_k32 (learned) | 9.73% | +0.79% | 836.7 | 455.3 | 0.0603 |
| kmeans_k256 (learned) | 9.16% | +0.22% | 836.9 | 728.5 | 0.0596 |

#### Tiny/Base-EN Cross-Checkpoint Key Findings

- **8-bit lossless-ness (Rule 7) extends down to 39M**, confirmed via three independent methods on Tiny-EN-ours: INT8 naive (-0.15%), FP8 naive (+0.25%), BnB INT8 (+0.15%) all stay within a quarter-point of FP16. Base-EN-ours goes further - INT8 naive and FP8 naive both BEAT FP16 (-0.27%, -0.19%), a genuine regularization effect at 74M.
- **4-bit naive is catastrophic at both 39M and 74M, not merely fragile.** Tiny-EN-ours FP4 naive (30.96%) and Base-EN-ours FP4 naive (42.08%) are both far worse than Small-EN's already-fragile 12.33% - the EN 4-bit cliff (Rule 11) steepens further as capacity shrinks below 244M, not just at the smallest size tested.
- **Percentile clipping is uniformly devastating at every bit-width tested on Tiny-EN-ours, including 8-bit** - INT8 pct (106.85%) and FP8 pct (97.90%) both exceed 100% WER, unprecedented at larger scale (worst prior case: Small-EN INT8 pct 29.68%). Rule 15 (pct damage inversely proportional to capacity) has a floor below which pct is unusable at ANY bit-width.
- **BnB's 4-bit safety margin, reliable at 244M-769M scale, does NOT hold at 39M or 74M.** BnB FP4 shows real degradation at both Tiny-EN-ours (20.50%, +5.97%) and Base-EN-ours (15.74%, +3.83%) - contrast Medium-EN's BnB FP4 (8.93%, virtually identical to FP16). BnB's calibrated grids delay the cliff relative to naive 4-bit but do not eliminate it below 244M.
- **Grid preference reverses at small scale, contradicting the established EN pattern.** Rule 12 found FP4 beats NF4 for Small-EN and Medium-EN. At both 39M and 74M, NF4 clearly beats FP4 (Tiny-EN-ours: 16.60% vs 20.50%; Base-EN-ours: 12.82% vs 15.74%) despite both being EN-fine-tuned - grid preference depends on capacity as well as language/distribution shape, not language/distribution shape alone. The three-condition theory (Rule 13) needs a capacity term.
- **Training recipe matters as much as architecture for compression robustness.** Comparing the two independently-trained tiny.en checkpoints at matched architecture: Tiny-EN-Dutta's INT4 naive (648.26%) and FP4 naive (287.25%) are both far worse than Tiny-EN-ours' (611.04%, 30.96%) - particularly FP4 naive, nearly 10x worse on Dutta's checkpoint. Yet Tiny-EN-Dutta's BnB NF4 (14.41%) is close to its own FP16 baseline while Tiny-EN-ours' BnB FP4 (20.50%) shows more degradation - the two checkpoints are not uniformly more or less robust than each other, they diverge differently by method, suggesting the specific weight distribution each training run converges to (not just the training data volume/filtering) interacts differently with different quantization grids.
- **K-means at k=256 is consistently competitive or better across every fine-tuned model tested so far**, including the two smallest: Tiny-EN-ours (15.61%, beats every naive/pct method except INT8/FP8/BnB-INT8, and beats BnB FP4/NF4 too) and Tiny-EN-Dutta (13.52%, better than everything except FP16/INT8/FP8/BnB-INT8/BnB-NF4) both confirm the k=256 convergence pattern first established on Medium-EN and Small-multilingual extends down to 39M scale.

**Note:** the k-means sweep for Base-EN-ours is included in the cross-model table below (k=16: 357.93%, k=32: 25.62%, k=256: 12.61%). The `all_packed` result files for Tiny-EN-Dutta predate a pipeline fix and are not reported.

---

#### Cross-Model Comparison (All Six Checkpoints, All Corrected Protocol)

| Method | Tiny-EN-ours | Tiny-EN-Dutta | Base-EN-ours | Small-EN | Small-multilingual | Medium-EN |
|---|---|---|---|---|---|---|
| FP16 | 14.53% | 12.06% | 11.91% | 9.16% | 9.91% | 8.94% |
| Paper baseline | — | 15.9%/11.8%† | — | 9.11% | 11.80% | 8.91% |
| INT8 naive | **14.38%** | 12.24% | **11.64%** | 9.09% | 9.67% | 9.25% |
| FP8 naive | 14.78% | 12.41% | 11.72% | **8.99%** | 9.92% | 9.12% |
| FP4 naive | 30.96% | 287.25% | 42.08% | 12.33% | 10.12% | 9.22% |
| INT4 naive | 611.04% | 648.26% | 578.50% | 24.81% | 11.38% | 9.20% |
| BnB INT8 | 14.68% | **12.07%** | 11.91% | 9.01% | 9.74% | 9.18% |
| BnB NF4 | 16.60% | 14.41% | 12.82% | 9.42% | 9.76% | 9.19% |
| BnB FP4 | 20.50% | 58.82% | 15.74% | 9.29% | 9.87% | **8.93%** |
| kmeans_k256 | 15.61% | 13.52% | 12.61% | 16.01% | **9.61%** | 9.16% |

*Bold = best (lowest WER) method for that model among the nine compression methods shown. † Dutta et al. report two numbers on their own two differently-filtered test-set versions (A/B), not a single directly comparable figure - see the Tiny-EN-Dutta table's own note above.*

**Grid Preference Reversal Finding (revised with all six models - the pattern is capacity-dependent, not simply language-dependent as first appeared with three models):**
- **NF4 beats FP4 at every capacity below 244M, regardless of language:** Tiny-EN-ours (16.60% vs 20.50%, NF4 wins by 3.90pp), Tiny-EN-Dutta (14.41% vs 58.82%, NF4 wins by a dramatic 44.41pp), Base-EN-ours (12.82% vs 15.74%, NF4 wins by 2.92pp) - all three are EN-fine-tuned, yet NF4 wins every time at small scale.
- **NF4 also wins for Small-multilingual** (9.76% vs 9.87%, by 0.11pp) - consistent with the original near-Gaussian-weights explanation.
- **FP4 only wins for EN-fine-tuned models AT 244M and above:** Small-EN (9.29% vs 9.42%, FP4 wins by 0.13pp) and Medium-EN (8.93% vs 9.19%, FP4 wins by 0.26pp) are the ONLY two cases in the entire six-model comparison where FP4 beats NF4.
- **Revised interpretation:** the original three-model finding ("EN fine-tuning favors FP4, multilingual favors NF4") was a coincidence of the specific capacities tested, not a clean language-based rule. The fuller picture is that FP4's advantage for EN-fine-tuned weight distributions requires sufficient capacity (≥244M) to manifest - below that, NF4's Gaussian-quantile grid wins regardless of training language, exactly the same capacity-dependence already identified in the Tiny/Base-EN Cross-Checkpoint Findings above for the same underlying reason (Rule 12 needs a capacity term, not just a language term).

#### Week 8-10 Key Findings

- **BnB FP4 Medium-EN (8.93%) matches paper (8.91%) at 69.2% smaller size** - 448.9 vs 1456.9, practically identical WER. Best result of entire study
- **FP8 naive beats paper for Small-EN (8.99% < 9.11%)** - domain regularization from FP8 exponential quantization noise removes slight overfit, improving generalization
- **4-bit cliff much steeper for EN model than multilingual**:
  - Small multilingual: FP4 naive +0.34%, INT4 naive +1.63%
  - Small-EN: FP4 naive +3.17%, INT4 naive +15.65% (10× steeper)
  - English-only fine-tuning creates highly specialized weights needing >4-bit precision
- **BnB FP4 beats BnB NF4 for EN models** (Small: 9.29% vs 9.42%, Medium: 8.93% vs 9.19%) - English fine-tuning shifts weight distribution away from Gaussian, making NF4 Gaussian quantile grid suboptimal vs FP4 proprietary grid
- **Medium more robust than Small at 4-bit**: BnB FP4 Medium +0.01% vs Small +0.13% - larger capacity absorbs 4-bit quantization noise better
- **4-bit grid reversal at scale**: Small-EN FP4 beats INT4 by 12.48% (exponential essential at 244M). Medium-EN INT4 (9.20%) marginally beats FP4 (9.22%) - grid irrelevant at 769M. INT4 also 21% faster RTF (0.0387 vs 0.0489). Crossover between 244M and 769M params
- **Complete deployment recommendations**: Edge: BnB FP4 Small 9.29% 177.6. Balanced: FP8 naive Small 8.99% 310.6. Best: BnB FP4 Medium 8.93% 448.9 (matches paper at 69.2% smaller)
- **K-means codebook quantization FAILS on English-only fine-tuned models** (script 19_kmeans_quantization.py, corrected protocol on Small-EN):
  - kmeans_k16 (200): 519.50% catastrophic; kmeans_k32 (200): 124.97% catastrophic
  - **Small-EN kmeans_k256 (full): 16.01%** - 7% worse than fixed FP8 (8.99%) at same storage
  - **Medium-EN kmeans_k16 (full): 11.60%** - 2.4% worse than fixed FP4 (9.22%)
  - **Medium-EN kmeans_k32 (full): 9.73%** - between fixed INT4/INT8, functional at 5-bit
  - **Medium-EN kmeans_k256 (full): 9.16%** - matches fixed FP8 (9.12%) within noise! Model capacity rescues learned codebooks at 8-bit for larger models
  - **Logarithmic convergence**: Medium k-means WER asymptotes to fixed FP8 as k→∞. Diminishing returns after k=32
  - vs Small-multilingual kmeans_k16 (full 3972 chunks): 16.20% WER (functional, though weaker than k32/k256)
  - Root cause: EN fine-tuning creates highly non-Gaussian weight patterns with heavy tails; k-means with 50K sample (8.5% of weights) cannot capture EN's specialized sparse tail structure; K centroids miss critical outlier weights that carry EN-specific children's speech adaptations
  - Fixed exponential grids (FP4 E2M1: 12.33%) and quantile grids (BnB NF4: 9.42%) succeed because they don't depend on sampling and preserve outlier structure
  - **New finding**: Learned codebook quantization requires near-Gaussian weight distributions; fine-tuned domain-specific models violate this assumption and require hand-designed structural grids

---

#### Supplementary: Negative Results - Percentile Clipping and Low-Bit Quantization

To establish the complete boundaries of viable quantization for KID-Whisper models, we systematically documented all failed methods. This section presents percentile clipping (pct) results and sub-4-bit results across all three variants.

#### Percentile Clipping (99.9) Results - All Three Variants

*Percentile clipping truncates weights above the 99.9th percentile before quantization. Effective for pre-trained models (Rule 3), harmful for fine-tuned models (Rule 5).*

| Method | Small-EN Naive | Small-EN pct | Small-multi Naive | Small-multi pct | Medium-EN Naive | Medium-EN pct |
|---|---|---|---|---|---|---|
| INT8 | 9.09% | **29.68% (+20.59%)** | 9.67% | 14.43% (+4.76%) | 9.25% | 9.93% (+0.68%) |
| FP8 | 8.99% | **32.19% (+23.20%)** | 9.92% | 16.01% (+6.09%) | 9.12% | 10.27% (+1.15%) |
| INT4 | 24.81% | **77.53% (+52.72%)** | 11.38% | 33.64% (+22.26%) | 9.20% | 10.05% (+0.85%) |
| FP4 | 12.33% | **40.92% (+28.59%)** | 10.12% | 19.90% (+9.78%) | 9.22% | 10.30% (+1.08%) |

**Percentile clipping damage scaling with model capacity:**
- Small-EN (244M, fine-tuned): +20% to +52% damage - percentile devastating
- Small-multilingual (244M, multilingual): +5% to +22% damage - significantly harmful
- Medium-EN (769M, fine-tuned): +0.68% to +1.15% damage - essentially free
- **Novel finding**: Model capacity nearly eliminates percentile damage. At 769M+ params, percentile clipping becomes essentially cost-free due to weight redundancy

**Cross-model damage ratios:**
- Small-EN pct damage is 2-2.3× worse than Small-multilingual (EN fine-tuning creates fragile outliers)
- Medium-EN pct damage is 30-62× LESS than Small-EN (model capacity absorbs outlier destruction)

#### Sub-4-bit Quantization Results (Small-EN Complete + Medium-EN INT2)

*Documents the lower boundary of viable quantization. All methods below 4-bit are unusable.*

**Small-EN low-bit results (full 3972 chunks):**

| Method | WER% | RTF | Failure Mode |
|---|---|---|---|
| INT2 naive | 928.25% | 0.132 | ❌ Catastrophic hallucination |
| INT2 pct | 100.00% | 0.124 | ❌ Empty output |
| INT1 naive | 200.92% | 0.125 | ❌ 1-bit + linear grid useless |
| FP2 naive | 885.83% | 0.156 | ❌ No-zero hallucination |
| FP2 pct | 636.16% | 0.155 | ❌ Still hallucinates |
| FP1 naive | 137.65% | 0.150 | ❌ "Least worst" 1-bit |

**Medium-EN INT2 naive verification:**
- Medium-EN INT2 naive: 100.00% WER (produces empty/minimal output)
- Contrast: Small-EN INT2 naive 928% (hallucinates), Medium-EN 100% (silences)
- **Model capacity affects failure mode but not viability**: 2-bit is unusable at both 244M and 769M scales

**Key findings on low-bit boundaries:**
1. **INT2 naive worst on Small-EN** (928%) vs FP2 naive (885%) - EN specialized weights need >2-bit precision
2. **FP1 naive least-worst 1-bit** (137%) - exponential single-bit somehow captures more than sign-only INT1 (200%)
3. **Percentile clipping LIMITS hallucination** at 2-bit: fp2_pct 636% < fp2_naive 885% - because less signal remains to hallucinate with
4. **Medium capacity does not rescue 2-bit** - both models 100%+ WER, just different failure modes

**Complete quantization spectrum documented (Small-EN):**

| Bit width | Best Naive | Best pct | Best BnB | Verdict |
|---|---|---|---|---|
| 16-bit | FP16: 9.16% | — | — | ✅ Baseline |
| 8-bit | FP8: 8.99% | INT8: 29.68% | BnB INT8: 9.01% | ✅ Best naive/BnB, ❌ pct |
| 4-bit | FP4: 12.33% | FP4: 40.92% | BnB FP4: 9.29% | ⚠️ Naive cliff, ✅ BnB, ❌ pct |
| 2-bit | FP2: 885% | INT2: 100% | — | ❌ All fail |
| 1-bit | FP1: 137% | — | — | ❌ All fail |

**Practical minimum viable bit-width for children's ASR: 4-bit** (via BnB NF4/FP4 with true nibble packing)

**Cross-model comparison at same bit-width:**

| Bit width | Method | Small-EN WER | Medium-EN WER | Cross-model gap |
|---|---|---|---|---|
| 4-bit | BnB FP4 (fixed) | 9.29% | 8.93% | -0.36% |
| 4-bit | BnB NF4 (fixed) | 9.42% | 9.19% | -0.23% |
| 4-bit | FP4 naive (fixed) | 12.33% | 9.22% | -3.11% |
| 4-bit | kmeans_k16 (learned) | 519.50% (200) | 11.60% | catastrophic vs functional |
| 5-bit | kmeans_k32 (learned) | 124.97% (200) | 9.73% | catastrophic vs competitive |
| 8-bit | FP8 naive (fixed) | 8.99% | 9.12% | +0.13% |
| 8-bit | INT8 naive (fixed) | 9.09% | 9.25% | +0.16% |
| 8-bit | kmeans_k256 (learned) | 16.01% | 9.16% | -6.85% |

**Head-to-head at 8-bit for Medium-EN (836.6):**
- FP8 naive (fixed exp):         9.12% WER
- kmeans_k256 (learned):         9.16% WER (+0.04%, essentially equivalent)
- INT8 naive (fixed linear):     9.25% WER

**Key k-means findings:**
1. **k=256 learned codebook matches fixed FP8 for Medium-EN** (9.16% vs 9.12%) - proving learned codebooks CAN work when given sufficient model capacity and enough centroids
2. **Small-EN k-means catastrophically fails at every k** - 244M params insufficient to absorb sampling noise from EN fine-tuned distributions
3. **Medium-EN k-means at 4-bit still loses by 2.66%** vs fixed FP4 - grid choice matters even for larger models at 4-bit
4. **Multilingual > EN for k-means resilience** (multilingual kmeans_k16: 16.20% functional, EN k=16: 519.50% catastrophic)

**Novel thesis contribution:** Learned codebook quantization (k-means, DeepCompression-style) viability requires the combination of:
- Near-Gaussian weight distribution (fine-tuning creates non-Gaussian sharp distributions)
- Sufficient model capacity to absorb sampling noise (244M insufficient, 769M rescues at 8-bit)
- Enough centroids (k=16, k=32 insufficient for EN; k=256 sufficient for Medium)

Fine-tuned domain-specific models require hand-designed structural grids (FP4 E2M1) or mathematical quantile grids (NF4) that don't depend on stochastic sampling. This is the first documented case of k-means quantization failure characterization across model sizes for fine-tuned children's ASR models.


---

---

#### Cross-Model FP16 Baseline Comparison (All Variants, Identical Protocol)

| Model | Params | FP16 Baseline |
|---|---|---|
| Tiny-EN (ours) | 39M | 14.53% |
| Tiny-EN (Dutta et al.) | 39M | 12.06% |
| Base-EN (ours) | 74M | 11.91% |
| Small-EN (Attia et al.) | 244M | 9.16% |
| Small-multilingual (Attia et al.) | 244M | 9.91% |
| Medium-EN (Attia et al.) | 769M | 8.94% |

Clean, monotonically-improving scaling result across the five same-recipe checkpoints: 14.53% (39M, ours) → 11.91% (74M, ours) → 9.16%/9.91% (244M) → 8.94% (769M). Both self-trained checkpoints (tiny-EN, base-EN) slot smoothly into the trend set by the three externally-trained variants, with no discontinuity at the training-source boundary. Tiny-EN (Dutta et al.) sits BELOW our own tiny-EN at the same 39M capacity (12.06% vs 14.53%) - a training-recipe effect, not a capacity effect, since architecture is identical; see the Tiny/Base-EN Key Findings above for how this recipe difference plays out under compression, not just at FP16. Full quantization sweeps now complete for all six checkpoints (k-means still pending for Base-EN-ours); pruning and combined pruning+quantization sweeps for tiny/base scale remain future work.

---

---

---

### ✅ Week 11-14 | Pruning Experiments: Magnitude + Wanda

**Protocol:** Same corrected pipeline as Week 8-10 for all pruning runs - HuggingFace `pipeline(chunk_length_s=30)`, Beam-5, batch=4, EnglishTextNormalizer. Full 3,972 test chunks per data point unless noted.

**Scripts:** `21_magnitude_pruning.py` (magnitude, per-layer whole-layer threshold) and `22_wanda_pruning.py` (Wanda, `|W|×||X||` importance, per-output-row comparison group, calibrated on 256 samples from `data/filtered/train`). Sparsity levels tested progressively one-by-one to allow cliff-position analysis between runs.

#### What Counts as "Prunable" Here

Both scripts target the same set of layers, via `get_prunable_linears()`: every `nn.Linear` layer in the model with at least 256 weights. This deliberately excludes:

- **The convolutional feature-extractor layers** (`Conv1d`, the first stage of Whisper's encoder that turns log-mel spectrograms into embeddings) - not `nn.Linear`, never touched.
- **LayerNorm and embedding layers** - also not `nn.Linear`, and typically small/structurally sensitive; excluded regardless of size.
- **Tiny Linear layers below the 256-weight threshold** - a handful of small projection layers fall under this floor and are left untouched; excluded specifically to avoid meaningless "pruning" of layers too small for a sparsity ratio to mean anything sensible.

This matches the exact same filtering logic already used in the quantization scripts (`18_kid_whisper_ptq.py` and others) for consistency across every compression technique in this study - a weight is either eligible for both pruning and quantization, or eligible for neither.

**In practice, this means "prunable" covers the large majority of each model's parameters** - the attention projections (Q/K/V/output) and feed-forward layers (`fc1`/`fc2`) throughout both the encoder and decoder stacks, which dominate parameter count in every Whisper size tested. The `total_prunable` figure reported in each table below is this exact count, not the model's full parameter count (which includes the excluded layers too, and is slightly higher).

**Sparsity is applied per-layer, not globally**: magnitude pruning sets exactly the target fraction of each individual Linear layer's smallest-magnitude weights to zero (a local, per-layer threshold), rather than pooling all prunable weights model-wide and applying one global threshold. Wanda pruning follows the same per-layer structure, but ranks importance via `|weight| × ||activation||` (calibrated on 256 samples from `data/filtered/train`) instead of raw magnitude, within each output row of a layer's weight matrix.

**Actual vs. theoretical size, reported for every table below:** this pipeline always measures dense FP16 storage as "actual" size - a pruned weight is set to exactly `0.0` but still occupies its full FP16 slot, so actual size never shrinks from pruning alone, regardless of sparsity level. "Theoretical" size projects what a real sparse storage format would achieve instead: the non-prunable portion of the model (excluded layers above) stays FP16 as-is; the pruned layers' surviving nonzero weights are stored at FP16 (2 bytes each); and a 1-bit-per-original-weight-position bitmask records which positions are zero versus nonzero. This is the simplest defensible sparse format to reason about, not the only possible one - real sparse kernels (e.g. Nvidia's 2:4 structured sparsity) could do better at specific sparsity ratios, but a plain bitmask format needs no special hardware support and is straightforward to verify by hand.

---

#### Magnitude Pruning - All Six Variants, Complete Results

*Protocol above; `21_magnitude_pruning.py`. Tables show WER, regime classification, actual/theoretical size in MB, and prunable-parameter counts (total / zeroed / remaining) for every variant tested, in the same sequence used throughout this study (tiny-scale first, then base, then small/medium scale).*

**Tiny-EN-ours** (`lokeshkumar79/kid-whisper-tiny-en-myst-ours`, FP16 baseline: 14.53%, 36,430,848 prunable params)

| Sparsity | WER% | vs FP16 | Regime | Actual (MB) | Theor. (MB) | Total | Zeroed | Remaining |
|---|---|---|---|---|---|---|---|---|
| 0% (FP16) | 14.53% | — | Baseline | 72.0 | 72.0 | 36,430,848 | 0 | 36,430,848 |
| **10%** | **14.21%** | **-0.32%** | ✅ Regularization | 72.0 | 69.4 | 36,430,848 | 3,644,283 | 32,786,565 |
| 20% | 14.17% | -0.36% | ✅ Lossless (best result) | 72.0 | 62.5 | 36,430,848 | 7,288,604 | 29,142,244 |
| 30% | 21.27% | +6.74% | ⚠️ Cliff onset | 72.0 | 55.5 | 36,430,848 | 10,935,150 | 25,495,698 |
| 40% | 146.23% | +131.70% | ❌ Cliff edge - catastrophic | 72.0 | 48.6 | 36,430,848 | 14,575,776 | 21,855,072 |
| 45% | 395.55% | +381.02% | ❌ Catastrophic | 72.0 | 45.1 | 36,430,848 | 16,396,946 | 20,033,902 |
| 50% | 421.55% | +407.02% | ❌ Catastrophic | 72.0 | 41.6 | 36,430,848 | 18,225,077 | 18,205,771 |

**Tiny-EN-Dutta** (`SatwikDutta/kid-whisper-tiny-en-myst`, FP16 baseline: 12.06%, 36,430,848 prunable params)

| Sparsity | WER% | vs FP16 | Regime | Actual (MB) | Theor. (MB) | Total | Zeroed | Remaining |
|---|---|---|---|---|---|---|---|---|
| 0% (FP16) | 12.06% | — | Baseline | 72.0 | 72.0 | 36,430,848 | 0 | 36,430,848 |
| **10%** | **12.08%** | **+0.02%** | ✅ Lossless | 72.0 | 69.4 | 36,430,848 | 3,643,733 | 32,787,115 |
| 20% | 14.27% | +2.21% | ⚠️ Mild degradation | 72.0 | 62.5 | 36,430,848 | 7,287,712 | 29,143,136 |
| 30% | 180.20% | +168.14% | ❌ Cliff already broken - earliest of all six | 72.0 | 55.5 | 36,430,848 | 10,932,393 | 25,498,455 |
| 40% | 210.42% | +198.36% | ❌ Catastrophic | 72.0 | 48.6 | 36,430,848 | 14,574,717 | 21,856,131 |
| 45% | 307.04% | +294.98% | ❌ Catastrophic (own peak) | 72.0 | 45.1 | 36,430,848 | 16,396,010 | 20,034,838 |
| 50% | 163.33% | +151.27% | ❌ Catastrophic (non-monotonic dip) | 72.0 | 41.6 | 36,430,848 | 18,220,604 | 18,210,244 |

**Base-EN-ours** (`lokeshkumar79/kid-whisper-base-en-myst-ours`, FP16 baseline: 11.91%, 70,594,560 prunable params)

| Sparsity | WER% | vs FP16 | Regime | Actual (MB) | Theor. (MB) | Total | Zeroed | Remaining |
|---|---|---|---|---|---|---|---|---|
| 0% (FP16) | 11.91% | — | Baseline | 138.5 | 138.5 | 70,594,560 | 0 | 70,594,560 |
| **10%** | **11.81%** | **-0.10%** | ✅ Regularization | 138.5 | 133.4 | 70,594,560 | 7,061,943 | 63,532,617 |
| 20% | 12.63% | +0.72% | ✅ Mild degradation | 138.5 | 119.9 | 70,594,560 | 14,122,155 | 56,472,405 |
| 30% | 14.24% | +2.33% | ⚠️ Approaching cliff | 138.5 | 106.5 | 70,594,560 | 21,185,773 | 49,408,787 |
| 40% | 349.83% | +337.92% | ❌ Cliff edge - steepest 40% degradation of all six | 138.5 | 93.0 | 70,594,560 | 28,246,553 | 42,348,007 |
| 45% | 750.64% | +738.73% | ❌ Catastrophic - worst result of all six variants at any sparsity | 138.5 | 86.3 | 70,594,560 | 31,779,890 | 38,814,670 |
| 50% | 731.20% | +719.29% | ❌ Catastrophic (non-monotonic dip) | 138.5 | 79.5 | 70,594,560 | 35,311,313 | 35,283,247 |

**Small-EN** (`aadel4/kid-whisper-small-en-myst`, FP16 baseline: 9.16%, 238,012,416 prunable params)

| Sparsity | WER% | vs FP16 | Regime | Actual (MB) | Theor. (MB) | Total | Zeroed | Remaining |
|---|---|---|---|---|---|---|---|---|
| 0% (FP16) | 9.16% | — | Baseline | 461.1 | 461.1 | 238,012,416 | 0 | 238,012,416 |
| **10%** | **9.01%** | **-0.15%** | ✅ Regularization | 461.1 | 444.1 | 238,012,416 | 23,810,158 | 214,202,258 |
| 20% | 9.16% | 0.00% | ✅ Lossless plateau | 461.1 | 398.6 | 238,012,416 | 47,622,348 | 190,390,068 |
| 30% | 9.34% | +0.18% | ✅ Near-lossless | 461.1 | 353.3 | 238,012,416 | 71,423,361 | 166,589,055 |
| 40% | 11.00% | +1.84% | ⚠️ Cliff begins - mildest 40% degradation of all six | 461.1 | 307.8 | 238,012,416 | 95,228,470 | 142,783,946 |
| 45% | 18.06% | +8.90% | ⚠️ Cliff transition | 461.1 | 285.1 | 238,012,416 | 107,137,668 | 130,874,748 |
| 50% | 279.78% | +270.62% | ❌ Catastrophic (hallucination) | 461.1 | 262.4 | 238,012,416 | 119,032,610 | 118,979,806 |

**Small-multilingual** (`aadel4/kid-whisper-small-myst`, FP16 baseline: 9.91%, 238,013,184 prunable params)

| Sparsity | WER% | vs FP16 | Regime | Actual (MB) | Theor. (MB) | Total | Zeroed | Remaining |
|---|---|---|---|---|---|---|---|---|
| 0% (FP16) | 9.91% | — | Baseline | 461.1 | 461.1 | 238,013,184 | 0 | 238,013,184 |
| 10% | 9.68% | -0.23% | ✅ Regularization | 461.1 | 444.1 | 238,013,184 | 23,809,219 | 214,203,965 |
| 20% | 9.86% | -0.05% | ✅ Lossless | 461.1 | 398.7 | 238,013,184 | 47,618,900 | 190,394,284 |
| 30% | 10.35% | +0.44% | ✅ Near-lossless | 461.1 | 353.3 | 238,013,184 | 71,420,744 | 166,592,440 |
| 40% | 17.54% | +7.63% | ⚠️ Cliff begins | 461.1 | 307.8 | 238,013,184 | 95,239,028 | 142,774,156 |
| 45% | 151.51% | +141.60% | ❌ Catastrophic (hallucination) | 461.1 | 285.1 | 238,013,184 | 107,142,418 | 130,870,766 |
| 50% | 359.03% | +349.12% | ❌ Catastrophic | 461.1 | 262.4 | 238,013,184 | 119,042,439 | 118,970,745 |

**Medium-EN** (`aadel4/kid-whisper-medium-en-myst`, FP16 baseline: 8.94%, 757,751,808 prunable params)

| Sparsity | WER% | vs FP16 | Regime | Actual (MB) | Theor. (MB) | Total | Zeroed | Remaining |
|---|---|---|---|---|---|---|---|---|
| 0% (FP16) | 8.94% | — | Baseline | 1456.9 | 1456.9 | 757,751,808 | 0 | 757,751,808 |
| 10% | 8.90% | -0.04% | ✅ Regularization | 1456.9 | 1402.7 | 757,751,808 | 75,800,174 | 681,951,634 |
| 20% | 8.92% | -0.02% | ✅ Lossless | 1456.9 | 1258.1 | 757,751,808 | 151,599,365 | 606,152,443 |
| **30%** | **8.88%** | **-0.06%** | ✅ Best pruning result overall (beats FP16) | 1456.9 | 1113.5 | 757,751,808 | 227,402,401 | 530,349,407 |
| 40% | 21.25% | +12.31% | ❌ Cliff | 1456.9 | 969.0 | 757,751,808 | 303,187,168 | 454,564,640 |
| 45% | 200.93% | +191.99% | ❌ Hallucination | 1456.9 | 896.7 | 757,751,808 | 341,094,103 | 416,657,705 |
| 50% | 99.99% | +91.05% | ❌ Empty output (different failure mode) | 1456.9 | 824.4 | 757,751,808 | 378,993,938 | 378,757,870 |

#### Cross-Model Magnitude Pruning Synthesis (All Six Variants)

| Model | Params | Cliff onset | 40% degradation | 45% degradation | 50% WER |
|---|---|---|---|---|---|
| Tiny-EN-ours | 37.76M | 20-30% | +131.70pp | +381.02pp | 421.55% |
| Tiny-EN-Dutta | 37.76M | 10-20% | +198.36pp | +294.98pp | 163.33% |
| Base-EN-ours | 70.6M | 20-30% | **+337.92pp (steepest)** | **+738.73pp (worst overall)** | **731.20% (2nd worst)** |
| Small-EN | 244M | 30-40% | +1.84pp (mildest) | +8.90pp (mildest) | 279.78% |
| Small-multilingual | 244M | 30-40% | +7.63pp | +141.60pp | 359.03% |
| Medium-EN | 769M | 30-40% | +12.31pp | +191.99pp | 99.99% (empty-output, not hallucination) |

**Three superlatives from the original three-variant analysis are overturned by the full six-model picture - flagged explicitly rather than silently corrected, since this is exactly the kind of revision that justifies extending a study's parameter range rather than stopping at three points:**

- **"Biggest regularization gain" was Small-multilingual (-0.23% at 10%) - now it's Tiny-EN-ours (-0.32%).** The full ranking at 10%: Tiny-EN-ours (-0.32) > Small-multilingual (-0.23) > Small-EN (-0.15) > Base-EN-ours (-0.10) > Medium-EN (-0.04) > Tiny-EN-Dutta (+0.02, the only checkpoint showing no regularization benefit at all at 10%). Regularization benefit does not track capacity monotonically - the smallest self-trained checkpoint shows the strongest effect, but the smallest externally-trained one shows none.
- **"Steepest cliff at 40%" was Medium-EN (+12.31pp) - now it's Base-EN-ours (+337.92pp), by a wide margin.** The full ranking: Base-EN-ours (+337.92) > Tiny-EN-Dutta (+198.36) > Tiny-EN-ours (+131.70) > Medium-EN (+12.31) > Small-multilingual (+7.63) > Small-EN (+1.84, mildest). All three tiny/base-scale checkpoints have a dramatically steeper 40% cliff than any of the three larger checkpoints - capacity clearly matters for cliff SEVERITY even though (per the finding below) it does not determine cliff LOCATION.
- **"Worst hallucination at 50%" was Small-multilingual (359.03%) - now it's Base-EN-ours (731.20%), more than double.** The full ranking: Base-EN-ours (731.20%) > Tiny-EN-ours (421.55%) > Small-multilingual (359.03%) > Small-EN (279.78%) > Tiny-EN-Dutta (163.33%) > Medium-EN (99.99%, the outlier - empty output rather than hallucination).
- **Cliff LOCATION remains capacity-independent across five of six checkpoints** (Small-EN/Small-multilingual/Medium-EN at 30-40%; Tiny-EN-ours/Base-EN-ours at 20-30%, close to the same window) - the one clear outlier is Tiny-EN-Dutta (10-20%, a full bracket earlier). Since Tiny-EN-ours is essentially the same architecture and parameter count as Tiny-EN-Dutta yet does not show this early cliff, capacity is ruled out as the explanation - this points to Dutta et al.'s different MyST training/filtering recipe as the cause, the same training-recipe-matters theme already established for this exact checkpoint pair under quantization (Week 8-10).
- **Cliff SEVERITY, unlike location, scales strongly and consistently with SMALLER capacity**, now confirmed with six data points instead of three: every tiny/base-scale checkpoint (37-70M) has a 40% degradation at least 10x steeper than any of the three larger checkpoints (244-769M). This was invisible with only three variants spanning 244-769M, where the differences looked comparatively modest (1.84pp to 12.31pp) - the true scale of capacity-dependent severity only becomes visible once the range extends down to tiny/base scale.
- **Medium-EN's 50% empty-output failure mode (99.99%) remains the sole exception to the hallucination pattern** across all six variants - every other checkpoint at every capacity, from 37M to 244M, hallucinates (WER well above 100%) rather than going silent at its worst tested sparsity level.
- **Contradicts common LLM pruning literature** (Han et al. 2016, Frankle & Carbin 2019) which claims 50% sparsity is lossless for large models - all six fine-tuned KID-Whisper variants, spanning nearly a 20x parameter range, are completely broken by 45-50%, including the three smallest and three largest checkpoints alike.

#### Wanda Pruning - All Six Variants, Complete Results

*Protocol above; `22_wanda_pruning.py`, calibrated on 256 samples from `data/filtered/train`. Same sequence as magnitude pruning. "N/T" = magnitude not tested at that sparsity level (magnitude sweep stopped at 50% for all six variants; Wanda was extended further for the three larger checkpoints to locate its own cliff).*

**Tiny-EN-ours** (FP16 baseline: 14.53%)

| Sparsity | Magnitude | Wanda | Wanda vs Magnitude | Actual (MB) | Theor. (MB) | Remaining Params |
|---|---|---|---|---|---|---|
| 0% (FP16) | 14.53% | 14.53% | — | 72.0 | 72.0 | 36,430,848 |
| 10% | **14.21%** | 14.73% | Magnitude better (-0.52) | 72.0 | 69.5 | 32,821,425 |
| 20% | 14.17% | **14.16%** | ~tied | 72.0 | 62.6 | 29,208,937 |
| 30% | 21.27% | **15.07%** | Wanda better (+6.20) | 72.0 | 55.5 | 25,517,061 |
| 40% | 146.23% | **22.56%** | **Wanda MASSIVELY better (+123.67)** | 72.0 | 48.7 | 21,904,922 |
| 45% | 395.55% | **36.75%** | **Wanda MASSIVELY better (+358.80)** | 72.0 | 45.2 | 20,099,393 |
| 50% | 421.55% | **114.12%** | **Wanda MASSIVELY better (+307.43)** | 72.0 | 41.6 | 18,210,634 |

**Tiny-EN-Dutta** (FP16 baseline: 12.06%)

| Sparsity | Magnitude | Wanda | Wanda vs Magnitude | Actual (MB) | Theor. (MB) | Remaining Params |
|---|---|---|---|---|---|---|
| 0% (FP16) | 12.06% | 12.06% | — | 72.0 | 72.0 | 36,430,848 |
| 10% | 12.08% | **12.03%** | Wanda better (+0.05) - crossover already here | 72.0 | 69.5 | 32,821,348 |
| 20% | 14.27% | **12.30%** | Wanda better (+1.97) | 72.0 | 62.6 | 29,208,902 |
| 30% | 180.20% | **13.44%** | **Wanda MASSIVELY better (+166.76)** | 72.0 | 55.5 | 25,517,190 |
| 40% | 210.42% | **16.78%** | **Wanda MASSIVELY better (+193.64)** | 72.0 | 48.7 | 21,904,759 |
| 45% | 307.04% | **34.22%** | **Wanda MASSIVELY better (+272.82)** | 72.0 | 45.2 | 20,099,025 |
| 50% | 163.33% | **127.63%** | Wanda better (+35.70) | 72.0 | 41.6 | 18,210,721 |

**Base-EN-ours** (FP16 baseline: 11.91%)

| Sparsity | Magnitude | Wanda | Wanda vs Magnitude | Actual (MB) | Theor. (MB) | Remaining Params |
|---|---|---|---|---|---|---|
| 0% (FP16) | 11.91% | 11.91% | — | 138.5 | 138.5 | 70,594,560 |
| 10% | 11.81% | **11.62%** | Wanda better (+0.19) - crossover already here | 138.5 | 133.4 | 63,553,778 |
| 20% | 12.63% | **11.81%** | Wanda better (+0.82) | 138.5 | 120.0 | 56,515,921 |
| 30% | 14.24% | **12.49%** | Wanda better (+1.75) | 138.5 | 106.6 | 49,478,284 |
| 40% | 349.83% | **14.62%** | **Wanda MASSIVELY better (+335.21)** | 138.5 | 93.2 | 42,439,973 |
| 45% | 750.64% | **18.33%** | **Wanda MASSIVELY better (+732.31)** - largest rescue of all six | 138.5 | 86.4 | 38,866,885 |
| 50% | 731.20% | **26.65%** | **Wanda MASSIVELY better (+704.55)** - 2nd largest rescue of all six | 138.5 | 79.5 | 35,287,616 |

**Small-EN** (FP16 baseline: 9.16%)

| Sparsity | Magnitude | Wanda | Wanda vs Magnitude | Actual (MB) | Theor. (MB) | Remaining Params |
|---|---|---|---|---|---|---|
| 0% (FP16) | 9.16% | 9.16% | — | 461.1 | 461.1 | 238,012,416 |
| 10% | **9.01%** | 9.28% | Magnitude better (-0.27) | 461.1 | 444.2 | 214,279,114 |
| 20% | **9.16%** | 9.58% | Magnitude better (-0.42) | 461.1 | 398.8 | 190,493,534 |
| 30% | **9.34%** | 10.28% | Magnitude better (-0.94) | 461.1 | 353.4 | 166,680,594 |
| 40% | 11.00% | **10.12%** | Wanda better (+0.88) - crossover here | 461.1 | 308.0 | 142,839,325 |
| 45% | 18.06% | **10.41%** | **Wanda MASSIVELY better (+7.65)** | 461.1 | 285.4 | 131,025,427 |
| 50% | 279.78% | **12.01%** | **Wanda MASSIVELY better (+267.77)** | 461.1 | 262.4 | 118,975,002 |
| 55% | N/T | 16.45% | Wanda degrading (+7.29 vs FP16) | — | — | — |
| 60% | N/T | 55.58% | Wanda's own cliff edge (9x steeper than 50→55 step) | 461.1 | 217.4 | 95,365,453 |
| 70% | N/T | 118.84% | Wanda broken (hallucination) | 461.1 | 171.9 | 71,518,022 |
| 80% | N/T | 99.92% | Wanda broken (failure mode shifts toward empty output) | 461.1 | 126.4 | 47,677,244 |

*55% row's size/parameter columns are genuinely missing, not just omitted for space: `0.55` was never added to the extraction script's checked sparsity list (only 0.10 increments plus 0.45 were included), a gap in the extraction tooling rather than the underlying JSON data being unavailable. The WER value itself (16.45%) is unaffected and comes from earlier documentation of this same experiment. Add `"0.55"` to `SPARSITY_LEVELS` in `extract_all_pruning.py` and re-run to fill this in if wanted.*

**Small-multilingual** (FP16 baseline: 9.91%)

| Sparsity | Magnitude | Wanda | Wanda vs Magnitude | Actual (MB) | Theor. (MB) | Remaining Params |
|---|---|---|---|---|---|---|
| 0% (FP16) | 9.91% | 9.91% | — | 461.1 | 461.1 | 238,013,184 |
| 10% | **9.68%** | 9.72% | Magnitude marginally better (~tied) | 461.1 | 444.4 | 214,368,302 |
| 20% | **9.86%** | 9.97% | Magnitude marginally better | 461.1 | 398.9 | 190,534,784 |
| 30% | 10.35% | **10.16%** | Wanda better - crossover here | 461.1 | 353.4 | 166,692,584 |
| 40% | 17.54% | **11.01%** | **Wanda better (+6.53)** | 461.1 | 308.0 | 142,842,951 |
| 45% | 151.51% | **11.65%** | **Wanda MASSIVELY better (+139.86)** | 461.1 | 285.4 | 131,027,780 |
| 50% | 359.03% | **14.31%** | **Wanda MASSIVELY better (+344.72)** | 461.1 | 262.4 | 118,975,822 |
| 60% | N/T | 157.15% | Wanda broken (+147.24) | 461.1 | 217.4 | 95,364,366 |
| 70% | N/T | 102.81% | Wanda broken (+92.90), WER drops from 60% but RTF stays flat | 461.1 | 171.9 | 71,520,115 |

**Medium-EN** (FP16 baseline: 8.94%)

| Sparsity | Magnitude | Wanda | Wanda vs Magnitude | Actual (MB) | Theor. (MB) | Remaining Params |
|---|---|---|---|---|---|---|
| 0% (FP16) | 8.94% | 8.94% | — | 1456.9 | 1456.9 | 757,751,808 |
| 10% | **8.90%** | 9.28% | Magnitude better (-0.38) | 1456.9 | 1403.1 | 682,177,636 |
| 20% | **8.92%** | 9.04% | Magnitude better (-0.12) | 1456.9 | 1258.9 | 606,557,004 |
| 30% | **8.88%** | 9.06% | Magnitude better (-0.18) | 1456.9 | 1113.7 | 530,454,920 |
| 40% | 21.25% | **9.57%** | **Wanda MASSIVELY better (+11.68)** - crossover here | 1456.9 | 969.6 | 454,868,643 |
| 45% | 200.93% | **9.64%** | **Wanda MASSIVELY better (+191.29)** | 1456.9 | 897.5 | 417,081,372 |
| 50% | 99.99% | **10.23%** | **Wanda MASSIVELY better (+89.76)** | 1456.9 | 824.4 | 378,753,442 |
| 60% | N/T | 109.78% | Wanda's cliff edge (+95.57 per-step, hallucination begins) | 1456.9 | 680.4 | 303,232,472 |
| 70% | N/T | 139.63% | Wanda broken | 1456.9 | 536.2 | 227,666,631 |
| 80% | N/T | 124.46% | Wanda broken, RTF below baseline (empty-output signature) | 1456.9 | 391.2 | 151,607,652 |

#### Cross-Model Wanda Pruning Synthesis (All Six Variants)

| Model | Crossover point | Rescue at 45% | Rescue at 50% | Own cliff (within tested range) |
|---|---|---|---|---|
| Tiny-EN-ours | 20% | +358.80pp | +307.43pp | Not clearly hit by 50% (114.12%, climbing) |
| Tiny-EN-Dutta | **10%** | +272.82pp | +35.70pp | Not clearly hit by 50% (127.63%, climbing) |
| Base-EN-ours | **10%** | **+732.31pp (largest)** | **+704.55pp (2nd largest)** | Not hit even at 50% (26.65%, mild) |
| Small-EN | 40% | +7.65pp | +267.77pp | 55-60% (edge: 12.01%→55.58%) |
| Small-multilingual | 30% | +139.86pp | +344.72pp | 50-60% (edge: 14.31%→157.15%) |
| Medium-EN | 40% | +191.29pp | +89.76pp | 55-60% (edge: ~10%→109.78%) |

**Two superlatives from the original three-variant analysis are overturned by the full six-model picture:**

- **"Largest absolute rescue at 50%" was Small-multilingual (+344.72pp) - now it's Base-EN-ours (+704.55pp), more than double.** At 45% the gap is even larger: Base-EN-ours rescues +732.31pp, more than 5x Small-multilingual's +139.86pp at the same sparsity. Base-EN-ours's magnitude-pruning cliff was so catastrophic (750.64% at 45%) that Wanda's rescue there is the largest effect of any kind observed anywhere in this pruning study.
- **"Earliest magnitude/Wanda crossover" was Small-multilingual (30%) - now it's a tie between Tiny-EN-Dutta and Base-EN-ours, both at 10%.** Full crossover ranking: Tiny-EN-Dutta/Base-EN-ours (10%) < Small-multilingual (30%) < Tiny-EN-ours (20%, sits between) < Small-EN/Medium-EN (40%, latest). Smaller-capacity checkpoints tend to cross over earlier, but Tiny-EN-ours (crossing at 20%) breaks a clean capacity ordering - training recipe likely plays a role here too, consistent with the Dutta-vs-ours divergence already established under magnitude pruning.

**Other findings, holding up across the full six-model comparison:**

- **No catastrophic cliff found within the tested 10-50% range for any of the three new checkpoints** - confirmed still true with the complete dataset. Base-EN-ours in particular remains the most Wanda-resilient checkpoint in the entire study (only 26.65% at 50%, +14.74pp), not yet showing any sign of an approaching cliff. Both tiny checkpoints ARE visibly accelerating by 45→50% (Tiny-ours: 36.75%→114.12%, +77.37pp step; Tiny-Dutta: 34.22%→127.63%, +93.41pp step) - consistent with their cliffs sitting just beyond 50%, unlike Base-EN-ours whose step (18.33%→26.65%, +8.32pp) shows no such acceleration yet.
- **Wanda reverses the Dutta training-recipe vulnerability found under magnitude pruning, confirmed with the complete sweep.** Dutta's checkpoint is better than or comparable to our own through 45% under Wanda (crossing over to worse only at 50%), the opposite of its magnitude-pruning result (catastrophically worse from 30% onward). This is not a fixed property of Dutta's weights - it is specific to which pruning method is used, mirroring the exact same method-dependent divergence already established under quantization (Week 8-10).
- **Cliff LOCATION for the three larger variants remains consistent under Wanda** (Small-EN and Medium-EN both have onset 50-55%, edge 55-60%; Small-multilingual's onset arrives earlier and steeper, 50-60% in a single step) - this matches the already-established Wanda relocates-but-does-not-eliminate-the-cliff finding, now confirmed unchanged by the addition of three more checkpoints at a completely different capacity range.
- **Rescue magnitude does not track capacity monotonically.** The single largest rescue in the whole study belongs to the second-smallest checkpoint by parameter count (Base-EN-ours, 70.6M), not the largest (Medium-EN, 769M) or the multilingual checkpoint that held the previous record. Rescue size appears to depend more on how catastrophic the underlying magnitude-pruning failure was to begin with (which Wanda is rescuing FROM) than on model capacity itself - Base-EN-ours had the single worst magnitude-pruning result of all six variants (750.64% at 45%), and correspondingly the single largest Wanda rescue at that same point.

#### Storage Note (applies to both magnitude and Wanda pruning)

Pruned models are still stored as dense FP16 (0.450 GB for Small, 1.423 GB for Medium) since sparse storage formats (CSR, COO, bitmask) only become efficient at >66% sparsity. Real size reduction requires either combining pruning with quantization (e.g. BnB FP4 + 50% Wanda pruning) or using specialized sparse kernels (Nvidia Ampere+ 2:4 pattern). This is a future work direction for the thesis.

**References:**
- Han et al. 2015, "Learning both Weights and Connections for Efficient Neural Networks", NeurIPS
- Han et al. 2016, "Deep Compression", ICLR
- Frankle & Carbin 2019, "The Lottery Ticket Hypothesis", ICLR (arXiv:1803.03635)
- Sun et al. 2023, "Wanda: A Simple and Effective Pruning Approach for Large Language Models" (arXiv:2306.11695)
- Frantar & Alistarh 2023, "SparseGPT" (arXiv:2301.00774)
- Lai et al. 2021, "PARP: Prune, Adjust and Re-Prune" (arXiv:2106.05933)

---


### ✅ Week 15 | Combined Pruning + Quantization

**Protocol:** Wanda pruning (per-output-row, calibrated on 256 samples from `data/filtered/train`) applied first, followed by post-training quantization on the pruned model. Same corrected pipeline evaluation as all prior weeks. Script: `24_combined_pruning_quantization.py`.

**Scope:** The paper subset now contains **168 completed configurations**: four English-only fine-tuned checkpoints (Tiny-EN-ours, Base-EN-ours, Small-EN, Medium-EN) × seven methods (`int8_naive`, `fp8_naive`, `int4_naive`, `fp4_naive`, `bnb_int8`, `bnb_fp4`, `bnb_nf4`) × six sparsities (10%, 20%, 30%, 40%, 45%, 50%). Adding `int4_naive` and `bnb_int8` contributes 48 runs to the previous 120-run paper subset. The broader Week 15 archive retains the original 30 runs each for Tiny-EN-Dutta and Small-multilingual: **228 runs total = 180 original + 48 added = 168 paper subset + 60 other runs**. No new INT4/BnB-INT8 results were supplied for those two other checkpoints. `int4_pct` remains deferred.

**Note on `bnb_nf4`'s theoretical size column:** an implementation gap meant `bnb_nf4` was missing from the script's `NOMINAL_BITS` lookup when it was added as a new method, causing its theoretical-size calculation to silently default to 8 bits instead of its real 4 bits (confirmed by the raw script output showing `bnb_nf4`'s theoretical size identical to `int8_naive`/`fp8_naive` rather than matching `bnb_fp4`, which shares the same true 4-bit packed format). The theoretical values shown below are corrected post-hoc using the same formula with the right bit-width for both Phase 1 and Phase 2 results; the underlying WER, RTF, and actual-size measurements were never affected by this bug. The fix is in place in the script for all future runs. A related gap meant `FP16_BASELINE` and `WANDA_ONLY_REF` were entirely missing entries for the three Phase 2 checkpoints, leaving `wer_delta_vs_fp16`/`wer_delta_vs_wanda_only` null in their JSON files - also fixed in the script for future runs, with the values shown below recomputed from the same reference data already established in Weeks 8-10 and 11-14.

**Order of operations:** prune first, then quantize - not the reverse. Pruning's importance ranking needs full FP16 precision to be meaningful; quantizing first would collapse weights onto a coarse grid before pruning could distinguish them. Zero always quantizes to zero in every scheme used here, so pruned entries stay exactly zero through quantization with no interaction to worry about on that front.

#### Tiny-EN-ours Complete (42/42) - Seven Methods × Six Sparsity Levels

**Tiny-EN-ours** (FP16 baseline: 14.53%)

BnBINT8 denotes `bnb_int8`; INT4 denotes `int4_naive`. Added runs include quantization-only theoretical size and total time; `—` means not supplied for the earlier runs. Delta columns are absolute percentage points.

| Sparsity | Method | WER% | ΔFP16 | ΔWandaOnly | Actual (MB) | Theor.Comb (MB) | RTF | Theor. Quant (MB) | Total Time (min) |
|---|---|---|---|---|---|---|---|---|---|
| 0% | **FP16 baseline** | 14.53% | 0.00 pp | — | — | — | — | — | — |
| 10% | INT8 | 14.40% | -0.13 pp | -0.33 pp | 75.4 | 38.2 | 0.0090 | — | — |
| 10% | FP8 | 14.66% | +0.13 pp | -0.07 pp | 75.4 | 38.2 | 0.0091 | — | — |
| 10% | FP4 | 31.86% | +17.33 pp | +17.13 pp | 75.4 | 22.5 | 0.0126 | — | — |
| 10% | BnBFP4 | 20.98% | +6.45 pp | +6.25 pp | 48.4 | 22.5 | 0.0091 | — | — |
| 10% | BnBNF4 | 16.46% | +1.93 pp | +1.73 pp | 48.4 | 22.5 | 0.0092 | — | — |
| 10% | BnBINT8 | 14.33% | -0.20 pp | -0.40 pp | 56.3 | 38.2 | 0.0156 | 37.3 | 31.0 |
| 10% | INT4 | 616.05% | +601.52 pp | +601.32 pp | 75.4 | 22.5 | 0.0341 | 19.9 | 67.7 |
| 10% | *Wanda-only ref* | *14.73%* | — | — | — | — | — | — | — |
| 20% | INT8 | 14.12% | -0.41 pp | -0.04 pp | 75.4 | 34.7 | 0.0089 | — | — |
| 20% | FP8 | 14.83% | +0.30 pp | +0.67 pp | 75.4 | 34.7 | 0.0090 | — | — |
| 20% | FP4 | 33.57% | +19.04 pp | +19.41 pp | 75.4 | 20.8 | 0.0128 | — | — |
| 20% | BnBFP4 | 20.28% | +5.75 pp | +6.12 pp | 48.4 | 20.8 | 0.0090 | — | — |
| 20% | BnBNF4 | 17.46% | +2.93 pp | +3.30 pp | 48.4 | 20.8 | 0.0092 | — | — |
| 20% | BnBINT8 | 14.14% | -0.39 pp | -0.02 pp | 56.3 | 34.7 | 0.0163 | 37.3 | 32.5 |
| 20% | INT4 | 643.22% | +628.69 pp | +629.06 pp | 75.4 | 20.8 | 0.0339 | 19.9 | 67.5 |
| 20% | *Wanda-only ref* | *14.16%* | — | — | — | — | — | — | — |
| 30% | INT8 | 15.04% | +0.51 pp | -0.03 pp | 75.4 | 31.2 | 0.0088 | — | — |
| 30% | FP8 | 15.01% | +0.48 pp | -0.06 pp | 75.4 | 31.2 | 0.0088 | — | — |
| 30% | FP4 | 33.98% | +19.45 pp | +18.91 pp | 75.4 | 19.0 | 0.0121 | — | — |
| 30% | BnBFP4 | 22.18% | +7.65 pp | +7.11 pp | 48.4 | 19.0 | 0.0089 | — | — |
| 30% | BnBNF4 | 16.64% | +2.11 pp | +1.57 pp | 48.4 | 19.0 | 0.0088 | — | — |
| 30% | BnBINT8 | 15.34% | +0.81 pp | +0.27 pp | 56.3 | 31.2 | 0.0153 | 37.3 | 30.5 |
| 30% | INT4 | 584.70% | +570.17 pp | +569.63 pp | 75.4 | 19.0 | 0.0340 | 19.9 | 67.5 |
| 30% | *Wanda-only ref* | *15.07%* | — | — | — | — | — | — | — |
| 40% | INT8 | 22.01% | +7.48 pp | -0.55 pp | 75.4 | 27.8 | 0.0093 | — | — |
| 40% | FP8 | 23.28% | +8.75 pp | +0.72 pp | 75.4 | 27.8 | 0.0094 | — | — |
| 40% | FP4 | 65.83% | +51.30 pp | +43.27 pp | 75.4 | 17.3 | 0.0165 | — | — |
| 40% | BnBFP4 | 37.06% | +22.53 pp | +14.50 pp | 48.4 | 17.3 | 0.0098 | — | — |
| 40% | BnBNF4 | 30.14% | +15.61 pp | +7.58 pp | 48.4 | 17.3 | 0.0100 | — | — |
| 40% | BnBINT8 | 22.44% | +7.91 pp | -0.12 pp | 56.3 | 27.8 | 0.0158 | 37.3 | 31.5 |
| 40% | INT4 | 682.91% | +668.38 pp | +660.35 pp | 75.4 | 17.3 | 0.0337 | 19.9 | 66.9 |
| 40% | *Wanda-only ref* | *22.56%* | — | — | — | — | — | — | — |
| 45% | INT8 | 36.93% | +22.40 pp | +0.18 pp | 75.4 | 26.0 | 0.0109 | — | — |
| 45% | FP8 | 38.90% | +24.37 pp | +2.15 pp | 75.4 | 26.0 | 0.0113 | — | — |
| 45% | FP4 | 111.75% | +97.22 pp | +75.00 pp | 75.4 | 16.5 | 0.0220 | — | — |
| 45% | BnBFP4 | 65.81% | +51.28 pp | +29.06 pp | 48.4 | 16.5 | 0.0125 | — | — |
| 45% | BnBNF4 | 56.90% | +42.37 pp | +20.15 pp | 48.4 | 16.5 | 0.0129 | — | — |
| 45% | BnBINT8 | 35.95% | +21.42 pp | -0.80 pp | 56.3 | 26.0 | 0.0184 | 37.3 | 36.6 |
| 45% | INT4 | 685.64% | +671.11 pp | +648.89 pp | 75.4 | 16.5 | 0.0333 | 19.9 | 66.2 |
| 45% | *Wanda-only ref* | *36.75%* | — | — | — | — | — | — | — |
| 50% | INT8 | 113.37% | +98.84 pp | -0.75 pp | 75.4 | 24.3 | 0.0171 | — | — |
| 50% | FP8 | 122.35% | +107.82 pp | +8.23 pp | 75.4 | 24.3 | 0.0172 | — | — |
| 50% | FP4 | 270.91% | +256.38 pp | +156.79 pp | 75.4 | 15.6 | 0.0338 | — | — |
| 50% | BnBFP4 | 267.53% | +253.00 pp | +153.41 pp | 48.4 | 15.6 | 0.0256 | — | — |
| 50% | BnBNF4 | 208.30% | +193.77 pp | +94.18 pp | 48.4 | 15.6 | 0.0227 | — | — |
| 50% | BnBINT8 | 115.87% | +101.34 pp | +1.75 pp | 56.3 | 24.3 | 0.0323 | 37.3 | 64.2 |
| 50% | INT4 | 764.34% | +749.81 pp | +650.22 pp | 75.4 | 15.6 | 0.0359 | 19.9 | 71.3 |
| 50% | *Wanda-only ref* | *114.12%* | — | — | — | — | — | — | — |

*Interaction pivot: Δ vs Wanda-only (synergy/neutral/compound signal)*

| Sparsity | INT8 | FP8 | FP4 | BnBFP4 | BnBNF4 | BnBINT8 | INT4 |
|---|---|---|---|---|---|---|---|
| 10% | -0.33 | -0.07 | +17.13 | +6.25 | +1.73 | -0.40 | +601.32 |
| 20% | -0.04 | +0.67 | +19.41 | +6.12 | +3.30 | -0.02 | +629.06 |
| 30% | -0.03 | -0.06 | +18.91 | +7.11 | +1.57 | +0.27 | +569.63 |
| 40% | -0.55 | +0.72 | +43.27 | +14.50 | +7.58 | -0.12 | +660.35 |
| 45% | +0.18 | +2.15 | +75.00 | +29.06 | +20.15 | -0.80 | +648.89 |
| 50% | -0.75 | +8.23 | +156.79 | +153.41 | +94.18 | +1.75 | +650.22 |

*Classified:*

| Sparsity | INT8 | FP8 | FP4 | BnBFP4 | BnBNF4 | BnBINT8 | INT4 |
|---|---|---|---|---|---|---|---|
| 10% | Mild synergy | Mild synergy | Moderate compound | Moderate compound | Neutral | Mild synergy | SEVERE compound |
| 20% | Mild synergy | Neutral | Moderate compound | Moderate compound | Moderate compound | Mild synergy | SEVERE compound |
| 30% | Mild synergy | Mild synergy | Moderate compound | Moderate compound | Neutral | Neutral | SEVERE compound |
| 40% | Mild synergy | Neutral | SEVERE compound | Moderate compound | Moderate compound | Mild synergy | SEVERE compound |
| 45% | Neutral | Moderate compound | SEVERE compound | SEVERE compound | SEVERE compound | Mild synergy | SEVERE compound |
| 50% | Mild synergy | Moderate compound | SEVERE compound | SEVERE compound | SEVERE compound | Neutral | SEVERE compound |

#### Tiny-EN-Dutta Complete (30/30) - Five Methods × Six Sparsity Levels

**Tiny-EN-Dutta** (FP16 baseline: 12.06%)

| Sparsity | Method | WER% | ΔFP16 | ΔWandaOnly | Actual (MB) | Theor.Comb (MB) | RTF |
|---|---|---|---|---|---|---|---|
| 10% | INT8 | 12.01% | -0.05% | -0.02% | 75.4 | 38.2 | 0.0061 |
| 10% | FP8 | 12.40% | +0.34% | +0.37% | 75.4 | 38.2 | 0.0062 |
| 10% | FP4 | 309.90% | +297.84% | +297.87% | 75.4 | 22.5 | 0.0319 |
| 10% | BnBFP4 | 60.50% | +48.44% | +48.47% | 48.4 | 22.5 | 0.0107 |
| 10% | BnBNF4 | 14.58% | +2.52% | +2.55% | 48.4 | 22.5 | 0.0063 |
| 10% | *Wanda-only ref* | *12.03%* | — | — | — | — | — |
| 20% | INT8 | 12.53% | +0.47% | +0.23% | 75.4 | 34.7 | 0.0061 |
| 20% | FP8 | 12.85% | +0.79% | +0.55% | 75.4 | 34.7 | 0.0062 |
| 20% | FP4 | 369.83% | +357.77% | +357.53% | 75.4 | 20.8 | 0.0331 |
| 20% | BnBFP4 | 93.07% | +81.01% | +80.77% | 48.4 | 20.8 | 0.0138 |
| 20% | BnBNF4 | 15.04% | +2.98% | +2.74% | 48.4 | 20.8 | 0.0062 |
| 20% | *Wanda-only ref* | *12.30%* | — | — | — | — | — |
| 30% | INT8 | 13.97% | +1.91% | +0.53% | 75.4 | 31.2 | 0.0062 |
| 30% | FP8 | 14.14% | +2.08% | +0.70% | 75.4 | 31.2 | 0.0062 |
| 30% | FP4 | 272.17% | +260.11% | +258.73% | 75.4 | 19.0 | 0.0292 |
| 30% | BnBFP4 | 55.61% | +43.55% | +42.17% | 48.4 | 19.0 | 0.0099 |
| 30% | BnBNF4 | 15.98% | +3.92% | +2.54% | 48.4 | 19.0 | 0.0063 |
| 30% | *Wanda-only ref* | *13.44%* | — | — | — | — | — |
| 40% | INT8 | 18.07% | +6.01% | +1.29% | 75.4 | 27.8 | 0.0064 |
| 40% | FP8 | 18.50% | +6.44% | +1.72% | 75.4 | 27.8 | 0.0064 |
| 40% | FP4 | 390.95% | +378.89% | +374.17% | 75.4 | 17.3 | 0.0348 |
| 40% | BnBFP4 | 159.65% | +147.59% | +142.87% | 48.4 | 17.3 | 0.0180 |
| 40% | BnBNF4 | 24.38% | +12.32% | +7.60% | 48.4 | 17.3 | 0.0066 |
| 40% | *Wanda-only ref* | *16.78%* | — | — | — | — | — |
| 45% | INT8 | 31.12% | +19.06% | -3.10% | 75.4 | 26.0 | 0.0072 |
| 45% | FP8 | 32.33% | +20.27% | -1.89% | 75.4 | 26.0 | 0.0073 |
| 45% | FP4 | 416.83% | +404.77% | +382.61% | 75.4 | 16.5 | 0.0345 |
| 45% | BnBFP4 | 464.02% | +451.96% | +429.80% | 48.4 | 16.5 | 0.0281 |
| 45% | BnBNF4 | 90.87% | +78.81% | +56.65% | 48.4 | 16.5 | 0.0129 |
| 45% | *Wanda-only ref* | *34.22%* | — | — | — | — | — |
| 50% | INT8 | 116.44% | +104.38% | -11.19% | 75.4 | 24.3 | 0.0133 |
| 50% | FP8 | 86.69% | +74.63% | -40.94% | 75.4 | 24.3 | 0.0119 |
| 50% | FP4 | 440.45% | +428.39% | +312.82% | 75.4 | 15.6 | 0.0354 |
| 50% | BnBFP4 | 446.99% | +434.93% | +319.36% | 48.4 | 15.6 | 0.0281 |
| 50% | BnBNF4 | 304.02% | +291.96% | +176.39% | 48.4 | 15.6 | 0.0230 |
| 50% | *Wanda-only ref* | *127.63%* | — | — | — | — | — |

*Interaction pivot: Δ vs Wanda-only (synergy/neutral/compound signal)*

| Sparsity | INT8 | FP8 | FP4 | BnBFP4 | BnBNF4 |
|---|---|---|---|---|---|
| 10% | -0.02 | +0.37 | +297.87 | +48.47 | +2.55 |
| 20% | +0.23 | +0.55 | +357.53 | +80.77 | +2.74 |
| 30% | +0.53 | +0.70 | +258.73 | +42.17 | +2.54 |
| 40% | +1.29 | +1.72 | +374.17 | +142.87 | +7.60 |
| 45% | -3.10 | -1.89 | +382.61 | +429.80 | +56.65 |
| 50% | -11.19 | -40.94 | +312.82 | +319.36 | +176.39 |

*Classified:*

| Sparsity | INT8 | FP8 | FP4 | BnBFP4 | BnBNF4 |
|---|---|---|---|---|---|
| 10% | Mild synergy | Neutral | SEVERE compound | SEVERE compound | Moderate compound |
| 20% | Neutral | Neutral | SEVERE compound | SEVERE compound | Moderate compound |
| 30% | Neutral | Neutral | SEVERE compound | SEVERE compound | Moderate compound |
| 40% | Neutral | Neutral | SEVERE compound | SEVERE compound | Moderate compound |
| 45% | Strong synergy | Strong synergy | SEVERE compound | SEVERE compound | SEVERE compound |
| 50% | Strong synergy | Strong synergy | SEVERE compound | SEVERE compound | SEVERE compound |

#### Base-EN-ours Complete (42/42) - Seven Methods × Six Sparsity Levels

**Base-EN-ours** (FP16 baseline: 11.91%)

BnBINT8 denotes `bnb_int8`; INT4 denotes `int4_naive`. Added runs include quantization-only theoretical size and total time; `—` means not supplied for the earlier runs. Delta columns are absolute percentage points.

| Sparsity | Method | WER% | ΔFP16 | ΔWandaOnly | Actual (MB) | Theor.Comb (MB) | RTF | Theor. Quant (MB) | Total Time (min) |
|---|---|---|---|---|---|---|---|---|---|
| 0% | **FP16 baseline** | 11.91% | 0.00 pp | — | — | — | — | — | — |
| 10% | INT8 | 11.57% | -0.34 pp | -0.05 pp | 122.0 | 72.8 | 0.0131 | — | — |
| 10% | FP8 | 11.93% | +0.02 pp | +0.31 pp | 122.0 | 72.8 | 0.0133 | — | — |
| 10% | FP4 | 44.24% | +32.33 pp | +32.62 pp | 122.0 | 42.5 | 0.0269 | — | — |
| 10% | BnBFP4 | 15.37% | +3.46 pp | +3.75 pp | 75.5 | 42.5 | 0.0132 | — | — |
| 10% | BnBNF4 | 12.75% | +0.84 pp | +1.13 pp | 75.5 | 42.5 | 0.0125 | — | — |
| 10% | BnBINT8 | 11.61% | -0.30 pp | -0.01 pp | 96.5 | 72.8 | 0.0239 | 71.2 | 47.5 |
| 10% | INT4 | 578.72% | +566.81 pp | +567.10 pp | 122.0 | 42.5 | 0.0549 | 37.5 | 109.2 |
| 10% | *Wanda-only ref* | *11.62%* | — | — | — | — | — | — | — |
| 20% | INT8 | 11.68% | -0.23 pp | -0.13 pp | 122.0 | 66.2 | 0.0130 | — | — |
| 20% | FP8 | 11.94% | +0.03 pp | +0.13 pp | 122.0 | 66.2 | 0.0132 | — | — |
| 20% | FP4 | 37.48% | +25.57 pp | +25.67 pp | 122.0 | 39.2 | 0.0246 | — | — |
| 20% | BnBFP4 | 15.26% | +3.35 pp | +3.45 pp | 75.5 | 39.2 | 0.0129 | — | — |
| 20% | BnBNF4 | 12.33% | +0.42 pp | +0.52 pp | 75.5 | 39.2 | 0.0123 | — | — |
| 20% | BnBINT8 | 12.01% | +0.10 pp | +0.20 pp | 96.5 | 66.2 | 0.0223 | 71.2 | 44.4 |
| 20% | INT4 | 576.07% | +564.16 pp | +564.26 pp | 122.0 | 39.2 | 0.0538 | 37.5 | 106.8 |
| 20% | *Wanda-only ref* | *11.81%* | — | — | — | — | — | — | — |
| 30% | INT8 | 12.69% | +0.78 pp | +0.20 pp | 122.0 | 59.4 | 0.0133 | — | — |
| 30% | FP8 | 12.49% | +0.58 pp | +0.00 pp | 122.0 | 59.4 | 0.0132 | — | — |
| 30% | FP4 | 35.75% | +23.84 pp | +23.26 pp | 122.0 | 35.8 | 0.0261 | — | — |
| 30% | BnBFP4 | 16.56% | +4.65 pp | +4.07 pp | 75.5 | 35.8 | 0.0134 | — | — |
| 30% | BnBNF4 | 13.51% | +1.60 pp | +1.02 pp | 75.5 | 35.8 | 0.0127 | — | — |
| 30% | BnBINT8 | 12.47% | +0.56 pp | -0.02 pp | 96.5 | 59.4 | 0.0227 | 71.2 | 45.1 |
| 30% | INT4 | 572.19% | +560.28 pp | +559.70 pp | 122.0 | 35.8 | 0.0527 | 37.5 | 104.8 |
| 30% | *Wanda-only ref* | *12.49%* | — | — | — | — | — | — | — |
| 40% | INT8 | 14.36% | +2.45 pp | -0.26 pp | 122.0 | 52.7 | 0.0135 | — | — |
| 40% | FP8 | 14.41% | +2.50 pp | -0.21 pp | 122.0 | 52.7 | 0.0135 | — | — |
| 40% | FP4 | 55.26% | +43.35 pp | +40.64 pp | 122.0 | 32.5 | 0.0270 | — | — |
| 40% | BnBFP4 | 22.69% | +10.78 pp | +8.07 pp | 75.5 | 32.5 | 0.0138 | — | — |
| 40% | BnBNF4 | 17.44% | +5.53 pp | +2.82 pp | 75.5 | 32.5 | 0.0130 | — | — |
| 40% | BnBINT8 | 14.54% | +2.63 pp | -0.08 pp | 96.5 | 52.7 | 0.0229 | 71.2 | 45.5 |
| 40% | INT4 | 584.04% | +572.13 pp | +569.42 pp | 122.0 | 32.5 | 0.0524 | 37.5 | 104.2 |
| 40% | *Wanda-only ref* | *14.62%* | — | — | — | — | — | — | — |
| 45% | INT8 | 18.31% | +6.40 pp | -0.02 pp | 122.0 | 49.3 | 0.0134 | — | — |
| 45% | FP8 | 17.86% | +5.95 pp | -0.47 pp | 122.0 | 49.3 | 0.0135 | — | — |
| 45% | FP4 | 52.22% | +40.31 pp | +33.89 pp | 122.0 | 30.7 | 0.0295 | — | — |
| 45% | BnBFP4 | 30.51% | +18.60 pp | +12.18 pp | 75.5 | 30.7 | 0.0134 | — | — |
| 45% | BnBNF4 | 22.77% | +10.86 pp | +4.44 pp | 75.5 | 30.7 | 0.0128 | — | — |
| 45% | BnBINT8 | 18.66% | +6.75 pp | +0.33 pp | 96.5 | 49.3 | 0.0231 | 71.2 | 46.0 |
| 45% | INT4 | 483.27% | +471.36 pp | +464.94 pp | 122.0 | 30.7 | 0.0513 | 37.5 | 101.9 |
| 45% | *Wanda-only ref* | *18.33%* | — | — | — | — | — | — | — |
| 50% | INT8 | 26.60% | +14.69 pp | -0.05 pp | 122.0 | 45.9 | 0.0134 | — | — |
| 50% | FP8 | 25.44% | +13.53 pp | -1.21 pp | 122.0 | 45.9 | 0.0134 | — | — |
| 50% | FP4 | 118.52% | +106.61 pp | +91.87 pp | 122.0 | 29.1 | 0.0400 | — | — |
| 50% | BnBFP4 | 51.30% | +39.39 pp | +24.65 pp | 75.5 | 29.1 | 0.0143 | — | — |
| 50% | BnBNF4 | 40.79% | +28.88 pp | +14.14 pp | 75.5 | 29.1 | 0.0137 | — | — |
| 50% | BnBINT8 | 28.15% | +16.24 pp | +1.50 pp | 96.5 | 45.9 | 0.0226 | 71.2 | 44.9 |
| 50% | INT4 | 427.81% | +415.90 pp | +401.16 pp | 122.0 | 29.1 | 0.0485 | 37.5 | 96.4 |
| 50% | *Wanda-only ref* | *26.65%* | — | — | — | — | — | — | — |

*Interaction pivot: Δ vs Wanda-only (synergy/neutral/compound signal)*

| Sparsity | INT8 | FP8 | FP4 | BnBFP4 | BnBNF4 | BnBINT8 | INT4 |
|---|---|---|---|---|---|---|---|
| 10% | -0.05 | +0.31 | +32.62 | +3.75 | +1.13 | -0.01 | +567.10 |
| 20% | -0.13 | +0.13 | +25.67 | +3.45 | +0.52 | +0.20 | +564.26 |
| 30% | +0.20 | +0.00 | +23.26 | +4.07 | +1.02 | -0.02 | +559.70 |
| 40% | -0.26 | -0.21 | +40.64 | +8.07 | +2.82 | -0.08 | +569.42 |
| 45% | -0.02 | -0.47 | +33.89 | +12.18 | +4.44 | +0.33 | +464.94 |
| 50% | -0.05 | -1.21 | +91.87 | +24.65 | +14.14 | +1.50 | +401.16 |

*Classified:*

| Sparsity | INT8 | FP8 | FP4 | BnBFP4 | BnBNF4 | BnBINT8 | INT4 |
|---|---|---|---|---|---|---|---|
| 10% | Mild synergy | Neutral | SEVERE compound | Moderate compound | Neutral | Mild synergy | SEVERE compound |
| 20% | Mild synergy | Neutral | SEVERE compound | Moderate compound | Neutral | Neutral | SEVERE compound |
| 30% | Neutral | Neutral | SEVERE compound | Moderate compound | Neutral | Mild synergy | SEVERE compound |
| 40% | Mild synergy | Mild synergy | SEVERE compound | Moderate compound | Moderate compound | Mild synergy | SEVERE compound |
| 45% | Mild synergy | Mild synergy | SEVERE compound | Moderate compound | Moderate compound | Neutral | SEVERE compound |
| 50% | Mild synergy | Strong synergy | SEVERE compound | SEVERE compound | Moderate compound | Neutral | SEVERE compound |

#### Small-EN Complete (42/42) - Seven Methods × Six Sparsity Levels

**Small-EN** (FP16 baseline: 9.16%)

Paper WER supplied with the added runs: 9.11%. All deltas here use the measured 9.16% FP16 baseline.

BnBINT8 denotes `bnb_int8`; INT4 denotes `int4_naive`. Added runs include quantization-only theoretical size and total time; `—` means not supplied for the earlier runs. Delta columns are absolute percentage points.

| Sparsity | Method | WER% | ΔFP16 | ΔWandaOnly | Actual (MB) | Theor.Comb (MB) | RTF | Theor. Quant (MB) | Total Time (min) |
|---|---|---|---|---|---|---|---|---|---|
| 0% | **FP16 baseline** | 9.16% | 0.00 pp | — | — | — | — | — | — |
| 10% | INT8 | 9.06% | -0.10 pp | -0.22 pp | 310.5 | 239.8 | 0.0196 | — | — |
| 10% | FP8 | 9.24% | +0.08 pp | -0.04 pp | 310.6 | 239.8 | 0.0198 | — | — |
| 10% | FP4 | 12.39% | +3.23 pp | +3.11 pp | 310.6 | 137.6 | 0.0248 | — | — |
| 10% | BnBFP4 | 9.75% | +0.59 pp | +0.47 pp | 177.6 | 137.6 | 0.0194 | — | — |
| 10% | BnBNF4 | 9.18% | +0.02 pp | -0.10 pp | 177.6 | 137.6 | 0.0186 | — | — |
| 10% | BnBINT8 | 9.27% | +0.11 pp | -0.01 pp | 272.1 | 239.8 | 0.0334 | 234.1 | 66.6 |
| 10% | INT4 | 24.84% | +15.68 pp | +15.56 pp | 310.5 | 137.6 | 0.0260 | 120.6 | 51.8 |
| 10% | *Wanda-only ref* | *9.28%* | — | — | — | — | — | — | — |
| 20% | INT8 | 9.36% | +0.20 pp | -0.22 pp | 310.5 | 217.2 | 0.0196 | — | — |
| 20% | FP8 | 9.45% | +0.29 pp | -0.13 pp | 310.6 | 217.2 | 0.0197 | — | — |
| 20% | FP4 | 12.77% | +3.61 pp | +3.19 pp | 310.6 | 126.3 | 0.0255 | — | — |
| 20% | BnBFP4 | 9.71% | +0.55 pp | +0.13 pp | 177.6 | 126.3 | 0.0193 | — | — |
| 20% | BnBNF4 | 9.79% | +0.63 pp | +0.21 pp | 177.6 | 126.3 | 0.0186 | — | — |
| 20% | BnBINT8 | 8.99% | -0.17 pp | -0.59 pp | 272.1 | 217.2 | 0.0317 | 234.1 | 63.2 |
| 20% | INT4 | 25.51% | +16.35 pp | +15.93 pp | 310.5 | 126.3 | 0.0265 | 120.6 | 52.9 |
| 20% | *Wanda-only ref* | *9.58%* | — | — | — | — | — | — | — |
| 30% | INT8 | 9.89% | +0.73 pp | -0.39 pp | 310.5 | 194.5 | 0.0199 | — | — |
| 30% | FP8 | 9.82% | +0.66 pp | -0.46 pp | 310.6 | 194.5 | 0.0209 | — | — |
| 30% | FP4 | 12.68% | +3.52 pp | +2.40 pp | 310.6 | 115.0 | 0.0251 | — | — |
| 30% | BnBFP4 | 9.87% | +0.71 pp | -0.41 pp | 177.6 | 115.0 | 0.0189 | — | — |
| 30% | BnBNF4 | 9.79% | +0.63 pp | -0.49 pp | 177.6 | 114.9 | 0.0187 | — | — |
| 30% | BnBINT8 | 9.89% | +0.73 pp | -0.39 pp | 272.1 | 194.5 | 0.0326 | 234.1 | 64.9 |
| 30% | INT4 | 22.81% | +13.65 pp | +12.53 pp | 310.5 | 115.0 | 0.0246 | 120.6 | 49.0 |
| 30% | *Wanda-only ref* | *10.28%* | — | — | — | — | — | — | — |
| 40% | INT8 | 9.94% | +0.78 pp | -0.18 pp | 310.5 | 171.7 | 0.0199 | — | — |
| 40% | FP8 | 9.93% | +0.77 pp | -0.19 pp | 310.6 | 171.7 | 0.0204 | — | — |
| 40% | FP4 | 13.85% | +4.69 pp | +3.73 pp | 310.6 | 103.6 | 0.0258 | — | — |
| 40% | BnBFP4 | 10.74% | +1.58 pp | +0.62 pp | 177.6 | 103.6 | 0.0195 | — | — |
| 40% | BnBNF4 | 10.23% | +1.07 pp | +0.11 pp | 177.6 | 103.6 | 0.0186 | — | — |
| 40% | BnBINT8 | 9.95% | +0.79 pp | -0.17 pp | 272.1 | 171.7 | 0.0332 | 234.1 | 66.2 |
| 40% | INT4 | 24.60% | +15.44 pp | +14.48 pp | 310.5 | 103.6 | 0.0258 | 120.6 | 51.4 |
| 40% | *Wanda-only ref* | *10.12%* | — | — | — | — | — | — | — |
| 45% | INT8 | 10.33% | +1.17 pp | -0.08 pp | 310.5 | 160.5 | 0.0198 | — | — |
| 45% | FP8 | 10.63% | +1.47 pp | +0.22 pp | 310.6 | 160.5 | 0.0208 | — | — |
| 45% | FP4 | 15.42% | +6.26 pp | +5.01 pp | 310.6 | 98.0 | 0.0257 | — | — |
| 45% | BnBFP4 | 11.62% | +2.46 pp | +1.21 pp | 177.6 | 98.0 | 0.0188 | — | — |
| 45% | BnBNF4 | 10.74% | +1.58 pp | +0.33 pp | 177.6 | 97.9 | 0.0184 | — | — |
| 45% | BnBINT8 | 10.21% | +1.05 pp | -0.20 pp | 272.1 | 160.5 | 0.0324 | 234.1 | 64.5 |
| 45% | INT4 | 26.79% | +17.63 pp | +16.38 pp | 310.5 | 98.0 | 0.0260 | 120.6 | 51.9 |
| 45% | *Wanda-only ref* | *10.41%* | — | — | — | — | — | — | — |
| 50% | INT8 | 11.96% | +2.80 pp | -0.05 pp | 310.5 | 148.9 | 0.0198 | — | — |
| 50% | FP8 | 12.05% | +2.89 pp | +0.04 pp | 310.5 | 148.9 | 0.0202 | — | — |
| 50% | FP4 | 17.45% | +8.29 pp | +5.44 pp | 310.5 | 92.2 | 0.0250 | — | — |
| 50% | BnBFP4 | 12.66% | +3.50 pp | +0.65 pp | 177.6 | 92.2 | 0.0190 | — | — |
| 50% | BnBNF4 | 12.44% | +3.28 pp | +0.43 pp | 177.6 | 92.2 | 0.0185 | — | — |
| 50% | BnBINT8 | 11.93% | +2.77 pp | -0.08 pp | 272.1 | 148.9 | 0.0324 | 234.1 | 64.5 |
| 50% | INT4 | 33.45% | +24.29 pp | +21.44 pp | 310.5 | 92.2 | 0.0289 | 120.6 | 57.6 |
| 50% | *Wanda-only ref* | *12.01%* | — | — | — | — | — | — | — |

*Interaction pivot: Δ vs Wanda-only (synergy/neutral/compound signal)*

| Sparsity | INT8 | FP8 | FP4 | BnBFP4 | BnBNF4 | BnBINT8 | INT4 |
|---|---|---|---|---|---|---|---|
| 10% | -0.22 | -0.04 | +3.11 | +0.47 | -0.10 | -0.01 | +15.56 |
| 20% | -0.22 | -0.13 | +3.19 | +0.13 | +0.21 | -0.59 | +15.93 |
| 30% | -0.39 | -0.46 | +2.40 | -0.41 | -0.49 | -0.39 | +12.53 |
| 40% | -0.18 | -0.19 | +3.73 | +0.62 | +0.11 | -0.17 | +14.48 |
| 45% | -0.08 | +0.22 | +5.01 | +1.21 | +0.33 | -0.20 | +16.38 |
| 50% | -0.05 | +0.04 | +5.44 | +0.65 | +0.43 | -0.08 | +21.44 |

*Classified:*

| Sparsity | INT8 | FP8 | FP4 | BnBFP4 | BnBNF4 | BnBINT8 | INT4 |
|---|---|---|---|---|---|---|---|
| 10% | Mild synergy | Mild synergy | Moderate compound | Neutral | Mild synergy | Mild synergy | Moderate compound |
| 20% | Mild synergy | Mild synergy | Moderate compound | Neutral | Neutral | Mild synergy | Moderate compound |
| 30% | Mild synergy | Mild synergy | Moderate compound | Mild synergy | Mild synergy | Mild synergy | Moderate compound |
| 40% | Mild synergy | Mild synergy | Moderate compound | Neutral | Neutral | Mild synergy | Moderate compound |
| 45% | Mild synergy | Neutral | Moderate compound | Neutral | Neutral | Mild synergy | Moderate compound |
| 50% | Mild synergy | Neutral | Moderate compound | Neutral | Neutral | Mild synergy | SEVERE compound |

#### Small-multilingual Complete (30/30) - Five Methods × Six Sparsity Levels

**Small-multilingual** (FP16 baseline: 9.91%)

| Sparsity | Method | WER% | ΔFP16 | ΔWandaOnly | Actual (MB) | Theor.Comb (MB) | RTF |
|---|---|---|---|---|---|---|---|
| 10% | INT8 | 9.73% | -0.18% | +0.01% | 310.5 | 239.9 | 0.0233 |
| 10% | FP8 | 9.99% | +0.08% | +0.27% | 310.6 | 239.9 | 0.0243 |
| 10% | FP4 | 9.97% | +0.06% | +0.25% | 310.6 | 137.7 | 0.0274 |
| 10% | BnBFP4 | 9.65% | -0.26% | -0.07% | 177.6 | 137.7 | 0.0229 |
| 10% | BnBNF4 | 9.83% | -0.08% | +0.11% | 177.6 | 137.6 | 0.0219 |
| 10% | *Wanda-only ref* | *9.72%* | — | — | — | — | — |
| 20% | INT8 | 10.15% | +0.24% | +0.18% | 310.5 | 217.2 | 0.0234 |
| 20% | FP8 | 10.05% | +0.14% | +0.08% | 310.6 | 217.2 | 0.0240 |
| 20% | FP4 | 10.67% | +0.76% | +0.70% | 310.6 | 126.4 | 0.0278 |
| 20% | BnBFP4 | 10.13% | +0.22% | +0.16% | 177.6 | 126.4 | 0.0237 |
| 20% | BnBNF4 | 10.42% | +0.51% | +0.45% | 177.6 | 126.3 | 0.0223 |
| 20% | *Wanda-only ref* | *9.97%* | — | — | — | — | — |
| 30% | INT8 | 10.23% | +0.32% | +0.07% | 310.5 | 194.5 | 0.0235 |
| 30% | FP8 | 10.16% | +0.25% | +-0.00% | 310.6 | 194.5 | 0.0235 |
| 30% | FP4 | 11.17% | +1.26% | +1.01% | 310.6 | 115.0 | 0.0279 |
| 30% | BnBFP4 | 10.31% | +0.40% | +0.15% | 177.6 | 115.0 | 0.0228 |
| 30% | BnBNF4 | 10.44% | +0.53% | +0.28% | 177.6 | 114.9 | 0.0221 |
| 30% | *Wanda-only ref* | *10.16%* | — | — | — | — | — |
| 40% | INT8 | 10.61% | +0.70% | -0.40% | 310.5 | 171.7 | 0.0233 |
| 40% | FP8 | 11.14% | +1.23% | +0.13% | 310.6 | 171.7 | 0.0242 |
| 40% | FP4 | 11.93% | +2.02% | +0.92% | 310.6 | 103.6 | 0.0282 |
| 40% | BnBFP4 | 11.00% | +1.09% | -0.01% | 177.6 | 103.6 | 0.0232 |
| 40% | BnBNF4 | 10.96% | +1.05% | -0.05% | 177.6 | 103.6 | 0.0219 |
| 40% | *Wanda-only ref* | *11.01%* | — | — | — | — | — |
| 45% | INT8 | 11.79% | +1.88% | +0.14% | 310.5 | 160.5 | 0.0234 |
| 45% | FP8 | 11.90% | +1.99% | +0.25% | 310.6 | 160.5 | 0.0238 |
| 45% | FP4 | 14.28% | +4.37% | +2.63% | 310.6 | 98.0 | 0.0289 |
| 45% | BnBFP4 | 12.53% | +2.62% | +0.88% | 177.6 | 98.0 | 0.0232 |
| 45% | BnBNF4 | 12.76% | +2.85% | +1.11% | 177.6 | 97.9 | 0.0225 |
| 45% | *Wanda-only ref* | *11.65%* | — | — | — | — | — |
| 50% | INT8 | 14.04% | +4.13% | -0.27% | 310.5 | 148.9 | 0.0240 |
| 50% | FP8 | 14.01% | +4.10% | -0.30% | 310.5 | 148.9 | 0.0241 |
| 50% | FP4 | 20.70% | +10.79% | +6.39% | 310.5 | 92.2 | 0.0325 |
| 50% | BnBFP4 | 16.73% | +6.82% | +2.42% | 177.6 | 92.2 | 0.0243 |
| 50% | BnBNF4 | 15.26% | +5.35% | +0.95% | 177.6 | 92.2 | 0.0224 |
| 50% | *Wanda-only ref* | *14.31%* | — | — | — | — | — |

*Interaction pivot: Δ vs Wanda-only (synergy/neutral/compound signal)*

| Sparsity | INT8 | FP8 | FP4 | BnBFP4 | BnBNF4 |
|---|---|---|---|---|---|
| 10% | +0.01 | +0.27 | +0.25 | -0.07 | +0.11 |
| 20% | +0.18 | +0.08 | +0.70 | +0.16 | +0.45 |
| 30% | +0.07 | +-0.00 | +1.01 | +0.15 | +0.28 |
| 40% | -0.40 | +0.13 | +0.92 | -0.01 | -0.05 |
| 45% | +0.14 | +0.25 | +2.63 | +0.88 | +1.11 |
| 50% | -0.27 | -0.30 | +6.39 | +2.42 | +0.95 |

*Classified:*

| Sparsity | INT8 | FP8 | FP4 | BnBFP4 | BnBNF4 |
|---|---|---|---|---|---|
| 10% | Neutral | Neutral | Neutral | Mild synergy | Neutral |
| 20% | Neutral | Neutral | Neutral | Neutral | Neutral |
| 30% | Neutral | Neutral | Neutral | Neutral | Neutral |
| 40% | Mild synergy | Neutral | Neutral | Mild synergy | Mild synergy |
| 45% | Neutral | Neutral | Moderate compound | Neutral | Neutral |
| 50% | Mild synergy | Mild synergy | Moderate compound | Moderate compound | Neutral |

#### Medium-EN Complete (42/42) - Seven Methods × Six Sparsity Levels

**Medium-EN** (FP16 baseline: 8.94%)

Paper WER supplied with the added runs: 8.91%. All deltas here use the measured 8.94% FP16 baseline; the supplied paper WER is recorded as provided, not independently reverified.

BnBINT8 denotes `bnb_int8`; INT4 denotes `int4_naive`. Added runs include quantization-only theoretical size and total time; `—` means not supplied for the earlier runs. Delta columns are absolute percentage points.

| Sparsity | Method | WER% | ΔFP16 | ΔWandaOnly | Actual (MB) | Theor.Comb (MB) | RTF | Theor. Quant (MB) | Total Time (min) |
|---|---|---|---|---|---|---|---|---|---|
| 0% | **FP16 baseline** | 8.94% | 0.00 pp | — | — | — | — | — | — |
| 10% | INT8 | 9.27% | +0.33 pp | -0.01 pp | 836.7 | 752.5 | 0.0472 | — | — |
| 10% | FP8 | 9.06% | +0.12 pp | -0.22 pp | 836.7 | 752.5 | 0.0500 | — | — |
| 10% | FP4 | 9.21% | +0.27 pp | -0.07 pp | 836.7 | 427.2 | 0.0614 | — | — |
| 10% | BnBFP4 | 8.99% | +0.05 pp | -0.29 pp | 448.9 | 427.2 | 0.0462 | — | — |
| 10% | BnBNF4 | 9.38% | +0.44 pp | +0.10 pp | 448.9 | 427.1 | 0.0448 | — | — |
| 10% | BnBINT8 | 9.02% | +0.08 pp | -0.26 pp | 784.9 | 752.5 | 0.0708 | 734.3 | 141.0 |
| 10% | INT4 | 9.26% | +0.32 pp | -0.02 pp | 836.7 | 427.2 | 0.0472 | 372.9 | 94.1 |
| 10% | *Wanda-only ref* | *9.28%* | — | — | — | — | — | — | — |
| 20% | INT8 | 9.08% | +0.14 pp | +0.04 pp | 836.7 | 680.4 | 0.0470 | — | — |
| 20% | FP8 | 9.02% | +0.08 pp | -0.02 pp | 836.7 | 680.4 | 0.0500 | — | — |
| 20% | FP4 | 9.35% | +0.41 pp | +0.31 pp | 836.7 | 391.2 | 0.0617 | — | — |
| 20% | BnBFP4 | 9.01% | +0.07 pp | -0.03 pp | 448.9 | 391.2 | 0.0464 | — | — |
| 20% | BnBNF4 | 9.28% | +0.34 pp | +0.24 pp | 448.9 | 391.0 | 0.0450 | — | — |
| 20% | BnBINT8 | 9.20% | +0.26 pp | +0.16 pp | 784.9 | 680.4 | 0.0709 | 734.3 | 141.2 |
| 20% | INT4 | 9.30% | +0.36 pp | +0.26 pp | 836.7 | 391.2 | 0.0468 | 372.9 | 93.3 |
| 20% | *Wanda-only ref* | *9.04%* | — | — | — | — | — | — | — |
| 30% | INT8 | 9.07% | +0.13 pp | +0.01 pp | 836.7 | 607.8 | 0.0471 | — | — |
| 30% | FP8 | 9.22% | +0.28 pp | +0.16 pp | 836.7 | 607.8 | 0.0474 | — | — |
| 30% | FP4 | 9.17% | +0.23 pp | +0.11 pp | 836.7 | 354.9 | 0.0598 | — | — |
| 30% | BnBFP4 | 9.22% | +0.28 pp | +0.16 pp | 448.9 | 354.9 | 0.0451 | — | — |
| 30% | BnBNF4 | 9.25% | +0.31 pp | +0.19 pp | 448.9 | 354.9 | 0.0452 | — | — |
| 30% | BnBINT8 | 9.23% | +0.29 pp | +0.17 pp | 784.9 | 607.8 | 0.0703 | 734.3 | 139.9 |
| 30% | INT4 | 9.31% | +0.37 pp | +0.25 pp | 836.7 | 354.9 | 0.0468 | 372.9 | 93.4 |
| 30% | *Wanda-only ref* | *9.06%* | — | — | — | — | — | — | — |
| 40% | INT8 | 9.68% | +0.74 pp | +0.11 pp | 836.7 | 535.8 | 0.0489 | — | — |
| 40% | FP8 | 9.45% | +0.51 pp | -0.12 pp | 836.7 | 535.8 | 0.0504 | — | — |
| 40% | FP4 | 9.51% | +0.57 pp | -0.06 pp | 836.7 | 318.9 | 0.0603 | — | — |
| 40% | BnBFP4 | 9.66% | +0.72 pp | +0.09 pp | 448.9 | 318.9 | 0.0464 | — | — |
| 40% | BnBNF4 | 9.45% | +0.51 pp | -0.12 pp | 448.9 | 318.7 | 0.0466 | — | — |
| 40% | BnBINT8 | 9.30% | +0.36 pp | -0.27 pp | 784.9 | 535.8 | 0.0738 | 734.3 | 147.0 |
| 40% | INT4 | 9.67% | +0.73 pp | +0.10 pp | 836.7 | 318.9 | 0.0478 | 372.9 | 95.3 |
| 40% | *Wanda-only ref* | *9.57%* | — | — | — | — | — | — | — |
| 45% | INT8 | 9.63% | +0.69 pp | -0.01 pp | 836.7 | 499.7 | 0.0491 | — | — |
| 45% | FP8 | 9.90% | +0.96 pp | +0.26 pp | 836.7 | 499.7 | 0.0487 | — | — |
| 45% | FP4 | 9.87% | +0.93 pp | +0.23 pp | 836.7 | 300.9 | 0.0603 | — | — |
| 45% | BnBFP4 | 9.83% | +0.89 pp | +0.19 pp | 448.9 | 300.9 | 0.0457 | — | — |
| 45% | BnBNF4 | 9.89% | +0.95 pp | +0.25 pp | 448.9 | 300.7 | 0.0467 | — | — |
| 45% | BnBINT8 | 10.02% | +1.08 pp | +0.38 pp | 784.9 | 499.7 | 0.0746 | 734.3 | 148.6 |
| 45% | INT4 | 9.83% | +0.89 pp | +0.19 pp | 836.7 | 300.9 | 0.0484 | 372.9 | 96.5 |
| 45% | *Wanda-only ref* | *9.64%* | — | — | — | — | — | — | — |
| 50% | INT8 | 10.28% | +1.34 pp | +0.05 pp | 836.7 | 463.2 | 0.0474 | — | — |
| 50% | FP8 | 10.46% | +1.52 pp | +0.23 pp | 836.7 | 463.2 | 0.0483 | — | — |
| 50% | FP4 | 11.05% | +2.11 pp | +0.82 pp | 836.7 | 282.6 | 0.0591 | — | — |
| 50% | BnBFP4 | 10.78% | +1.84 pp | +0.55 pp | 448.9 | 282.6 | 0.0451 | — | — |
| 50% | BnBNF4 | 10.82% | +1.88 pp | +0.59 pp | 448.9 | 282.6 | 0.0450 | — | — |
| 50% | BnBINT8 | 10.33% | +1.39 pp | +0.10 pp | 784.9 | 463.2 | 0.0740 | 734.3 | 147.3 |
| 50% | INT4 | 11.17% | +2.23 pp | +0.94 pp | 836.7 | 282.6 | 0.0488 | 372.9 | 97.4 |
| 50% | *Wanda-only ref* | *10.23%* | — | — | — | — | — | — | — |

*Interaction pivot: Δ vs Wanda-only (synergy/neutral/compound signal)*

| Sparsity | INT8 | FP8 | FP4 | BnBFP4 | BnBNF4 | BnBINT8 | INT4 |
|---|---|---|---|---|---|---|---|
| 10% | -0.01 | -0.22 | -0.07 | -0.29 | +0.10 | -0.26 | -0.02 |
| 20% | +0.04 | -0.02 | +0.31 | -0.03 | +0.24 | +0.16 | +0.26 |
| 30% | +0.01 | +0.16 | +0.11 | +0.16 | +0.19 | +0.17 | +0.25 |
| 40% | +0.11 | -0.12 | -0.06 | +0.09 | -0.12 | -0.27 | +0.10 |
| 45% | -0.01 | +0.26 | +0.23 | +0.19 | +0.25 | +0.38 | +0.19 |
| 50% | +0.05 | +0.23 | +0.82 | +0.55 | +0.59 | +0.10 | +0.94 |

*Classified:*

| Sparsity | INT8 | FP8 | FP4 | BnBFP4 | BnBNF4 | BnBINT8 | INT4 |
|---|---|---|---|---|---|---|---|
| 10% | Mild synergy | Mild synergy | Mild synergy | Mild synergy | Neutral | Mild synergy | Mild synergy |
| 20% | Neutral | Mild synergy | Neutral | Mild synergy | Neutral | Neutral | Neutral |
| 30% | Neutral | Neutral | Neutral | Neutral | Neutral | Neutral | Neutral |
| 40% | Neutral | Mild synergy | Mild synergy | Neutral | Mild synergy | Mild synergy | Neutral |
| 45% | Mild synergy | Neutral | Neutral | Neutral | Neutral | Neutral | Neutral |
| 50% | Neutral | Neutral | Neutral | Neutral | Neutral | Neutral | Neutral |

#### Cross-Model Synthesis (Original Five-Method Sweep: Six Variants, 180 Combinations)

The findings below describe the original five-method sweep. The seven-method paper-subset analysis follows separately; claims of uniqueness or worst-case behavior below are restricted to that original sweep.

**The tiny/base-scale data reveals a finding invisible in the original three-model study: a specific method (BnB FP4) becomes catastrophically fragile on a specific checkpoint (Tiny-EN-Dutta), at every sparsity level, not just at high sparsity.**

- **Tiny-EN-Dutta's BnB FP4 is SEVERE compound at all six sparsity levels without exception** (+48.47 to +429.80, worst additional degradation in the original 180-combination sweep). This is a sharp reversal from the pruning-alone finding (Week 11-14), where Wanda pruning *rescued* Dutta's checkpoint relative to Tiny-EN-ours - adding BnB FP4 quantization on top of that same Wanda pruning eliminates the rescue entirely and produces the worst additional degradation in that original sweep. Tiny-EN-ours's own BnB FP4 only turns SEVERE at the top two sparsity levels (45%, 50%); Base-EN-ours's only at 50%. Dutta's checkpoint is uniquely fragile to this specific method across its *entire* tested range, not just at high sparsity like the other two.
- **FP4 naive compounds at every sparsity on four of six models** (Tiny-EN-ours, Tiny-EN-Dutta, Base-EN-ours, Small-EN) - only Small-multilingual and Medium-EN show any non-compounding FP4 results at all (10 of 36 total FP4 combinations across the study, all from these two models, all at low-to-moderate sparsity before compounding emerges later).
- **INT8 naive never compounds on any of the six models, at any sparsity level tested** - the only method with a perfect record among the original five methods across all six checkpoints; the added BnB-INT8 runs also have zero compounding cases on the four paper checkpoints. This extends the three-model finding cleanly to the smaller-capacity checkpoints as well, reinforcing INT8 as the most broadly reliable compression choice found anywhere in this research.
- **Tiny-EN-Dutta's FP4 naive reaches +297.87 already at 10% sparsity** - the mildest sparsity tested - confirming this checkpoint's fragility to fixed 4-bit grids (already established under quantization alone in Week 8-10, and under magnitude pruning alone in Week 11-14) persists essentially unchanged when combined with even light pruning, rather than being something pruning either causes or masks.
- **The training-recipe divergence between the two tiny.en checkpoints, previously shown to reverse direction between magnitude pruning (Dutta far worse) and Wanda pruning alone (Dutta comparable-to-better), resolves toward "Dutta is more fragile" once quantization is added on top of Wanda pruning** - BnB FP4 and FP4 naive are both dramatically worse on Dutta than on Tiny-EN-ours across nearly the whole sparsity range, suggesting the earlier Wanda-pruning rescue does not extend to the combined pruning+quantization setting for this checkpoint pair.

**Updated completion: 168/168 paper configurations and 228 total Week 15 configurations.**


#### Updated Paper-Subset Analysis (Four Checkpoints, Seven Methods, 168 Configurations)

Compounding means Δ vs matched-sparsity Wanda-only >2 pp; severe compounding means >20 pp. Negative changes are described as synergy in the historical tables, but no statistical significance is implied. These categories do not indicate whether a configuration meets the separate +2 pp FP16 budget.

| Method | Runs | Compound (>2 pp) | Severe (>20 pp) | Mean ΔWandaOnly (pp) | Maximum ΔWandaOnly (pp) | Within +2 pp FP16 |
|---|---|---|---|---|---|---|
| INT8 | 24 | 0 | 0 | -0.12 | +0.20 | 17/24 |
| FP8 | 24 | 2 | 0 | +0.41 | +8.23 | 17/24 |
| BnBINT8 | 24 | 0 | 0 | +0.06 | +1.75 | 17/24 |
| INT4 | 24 | 18 | 13 | +291.00 | +660.35 | 5/24 |
| FP4 | 24 | 18 | 9 | +25.11 | +156.79 | 5/24 |
| BnBFP4 | 24 | 12 | 3 | +11.50 | +153.41 | 10/24 |
| BnBNF4 | 24 | 7 | 2 | +6.43 | +94.18 | 15/24 |

**Lowest-WER counts among the three 8-bit methods:** ties at the displayed two-decimal precision are counted for each tied method, so counts can exceed the number of cells.

| Group | Cells | INT8 | FP8 | BnBINT8 |
|---|---|---|---|---|
| Tiny/Base | 12 | 6 | 3 | 3 |
| Small/Medium | 12 | 4 | 3 | 5 |
| All four | 24 | 10 | 6 | 8 |

**Interpretation and paper update:**

The four-bit comparison remains favorable to NF4 in both paper groups:

| Method | Tiny/Base mean ΔWandaOnly (pp) | Tiny/Base maximum (pp) | Small/Medium mean ΔWandaOnly (pp) | Small/Medium maximum (pp) |
|---|---|---|---|---|
| INT4 | +573.84 | +660.35 | +8.17 | +21.44 |
| FP4 | +48.20 | +156.79 | +2.02 | +5.44 |
| BnBFP4 | +22.72 | +153.41 | +0.28 | +1.21 |
| BnBNF4 | +12.72 | +94.18 | +0.14 | +0.59 |

- Both naive INT8 and BnB-INT8 have zero compounding cases across their 24 paper-subset runs. The draft's statement that naive INT8 is the *only* method with no compounding cases is no longer supported. BnB-INT8's ΔWandaOnly ranges from -0.80 to +1.75 pp. Its high-sparsity Tiny WER can still be poor because the Wanda-only reference itself has degraded.
- Naive INT4 is severely compounding at all six sparsities for Tiny-EN-ours and Base-EN-ours. Small-EN compounds at all six (severely at 50%), whereas Medium-EN has no compounding cases. This gives 18/24 compounding cases, including 13 severe cases. The maximum added error is +660.35 pp for Tiny-EN-ours at 40% sparsity; the maximum total WER is 764.34% at 50%. These are different criteria for identifying the worst configuration.
- The draft's 8-bit winner claim must follow the counts above rather than the earlier five-method comparison. Any preference for naive INT8 over BnB-INT8 needs a stated criterion, such as the observed accuracy/runtime trade-off, rather than uniqueness of non-compounding behavior.
- Actual sizes and theoretical sizes are different measurements. For the added runs, BnB-INT8 actual sizes are 56.3, 96.5, 272.1, and 784.9 MB (Tiny through Medium), versus 75.4, 122.0, 310.5, and 836.7 MB for naive INT4. Actual sizes are constant across sparsity within each method/checkpoint, while theoretical combined sizes decrease. Preserve the supplied theoretical quantization and combined columns independently: some low-sparsity combined estimates exceed the quantization-only estimates, so these columns must not be assumed to use an identical storage accounting convention without checking the implementation.
- The newly supplied total times are recorded per run in the main tables. They do not supply calibration, pruning, or checkpoint-I/O breakdowns; no component times were inferred. Cross-batch RTF comparisons are descriptive unless hardware and evaluation conditions are confirmed identical.

#### Operating Points Under a +2 pp Budget (Paper Table 4)

Highest tested sparsity for each checkpoint group at which the compressed model stays within +2 pp of its FP16 WER (shared policy per group: INT8 at 30% for Tiny/Base and 45% for Small/Medium; BnB NF4 at 45% for Small/Medium, 30% for Base, and 10% for Tiny, whose WER at 30% is +2.11 pp). Theoretical size uses the sparse-storage convention defined under Actual vs. Theoretical size above, with the combined column from the tables in this Week and FP16 sizes from the pruning tables.

| Checkpoint | Method | Sparsity | WER% | Delta FP16 (pp) | Theor. Comb (MB) | FP16 (MB) | Theoretical reduction |
|---|---|---|---|---|---|---|---|
| Tiny-EN-ours | INT8 | 30% | 15.04% | +0.51 | 31.2 | 72.0 | 56.7% |
| Tiny-EN-ours | BnB NF4 | 10% | 16.46% | +1.93 | 22.5 | 72.0 | 68.8% |
| Base-EN-ours | INT8 | 30% | 12.69% | +0.78 | 59.4 | 138.5 | 57.1% |
| Base-EN-ours | BnB NF4 | 30% | 13.51% | +1.60 | 35.8 | 138.5 | 74.2% |
| Small-EN | INT8 | 45% | 10.33% | +1.17 | 160.5 | 461.1 | 65.2% |
| Small-EN | BnB NF4 | 45% | 10.74% | +1.58 | 97.9 | 461.1 | 78.8% |
| Medium-EN | INT8 | 45% | 9.63% | +0.69 | 499.7 | 1456.9 | 65.7% |
| Medium-EN | BnB NF4 | 45% | 9.89% | +0.95 | 300.7 | 1456.9 | 79.4% |

Medium-EN also stays within the budget at 50% (INT8 10.28%, BnB NF4 10.82%); 45% is kept as the shared Small/Medium policy. Over the 24 paper-subset configurations per method, the mean absolute change from the matched Wanda-only run is 0.165 pp for naive INT8 (maximum increase +0.20 pp) and 0.345 pp for BnB-INT8 (maximum increase +1.75 pp), computed from the per-checkpoint tables above.

#### Repetition-Loop Audit (MyST)

`scripts/analyze_repetition.py` scans every `*_mismatches.txt` file, pairs it with its result JSON, and for each configuration with WER of at least 100% reports (a) the share of mismatched utterances (chunks) in which a single word is repeated at least 20 times ("extreme repetition") and (b) the share of inserted words accounted for by the five most frequent inserted words. A failure of this kind is the looping hallucination described for Whisper in [21].

- All catastrophic configurations examined were dominated by repetition loops.
- **Magnitude pruning at 45%:** Base-EN-ours (750.64% WER) shows extreme repetition in 93.1% of its mismatched chunks and Tiny-EN-ours (395.55%) in 62.1%, the mechanism behind the size reversal.
- **Wanda + quantization at 50%, Tiny-EN-ours:** BnB NF4 gives 208.30% WER (26.5% extreme repetition) and INT8 naive gives 113.37% (13.5%).
- **Rule-based collapse of repeated words** (a validation of recoverability, not a reported method) brings Tiny-EN-ours at 50% Wanda from 113.37% to 42.27% (INT8) and from 208.30% to 50.93% (BnB NF4).
- The sub-4-bit and low-k k-means collapses examined in the same audit were likewise repetition-driven.

#### Size: Actual vs. Theoretical, and a Real Implementation Gap Worth Documenting

| Method | Sparsity | Actual GB | Theoretical (quant-only) GB | Theoretical (combined) GB | Tied-embedding overhead |
|---|---|---|---|---|---|
| fp8_naive | 30% | 0.303 | 0.229 | 0.190 | +0.074 GB (orphaned) |
| fp8_naive | 45% | 0.303 | 0.229 | 0.157 | +0.074 GB (orphaned) |
| bnb_fp4 | 30% | 0.173 | 0.118 | 0.112 | intact |
| bnb_fp4 | 45% | 0.173 | 0.118 | 0.096 | intact |
| fp4_naive | 30% | 0.303 | 0.118 | 0.112 | +0.074 GB (orphaned) |
| fp4_naive | 45% | 0.303 | 0.118 | 0.094 | +0.074 GB (orphaned) |

**A genuine implementation asymmetry, not a bug in the underlying method:** Whisper ties its output projection (`proj_out`) and decoder token embedding (`embed_tokens`) to the same underlying weight tensor (`config.tie_word_embeddings=True`, confirmed via direct `data_ptr()` comparison). Our own naive/pct quantization methods replace `proj_out` via `setattr()`-based module substitution, which orphans `embed_tokens` as a separate, still-FP16, full-size copy of a tensor that's already been quantized elsewhere - a genuine ~76 MB (0.074 GB) memory overhead, constant across sparsity levels (confirmed identical at both 30% and 45%, as expected for a tensor that's never itself pruned or quantized). **bitsandbytes' `from_pretrained`-based loading path does not have this problem** - confirmed directly via `data_ptr()` comparison after a real BnB reload, both weights remain the same `nn.Parameter`, correctly tied. This is a real, reportable practical advantage of loading-time integration over module-replacement-based quantization for any architecture with tied input/output embeddings, not specific to Whisper.

#### Timing Breakdown

| Method | Sparsity | Calib (min) | Prune (min) | Quant (min) | Ckpt I/O (min) | Inference (min) | End-to-end (min) |
|---|---|---|---|---|---|---|---|
| fp8_naive | 30% | 0.14 | ~0 | ~0 | - | 40.21 | 40.35 |
| bnb_fp4 | 30% | 0.14 | ~0 | - | 0.03 | 37.58 | 37.75 |
| fp4_naive | 30% | 0.16 | ~0 | 0.01 | - | ~50 | ~50 |

**Calibration and pruning overhead are negligible** (well under 1 minute combined) regardless of method - essentially all runtime is inference. `bnb_fp4` carries a small additional checkpoint save/reload cost (~2 min combined, see below) not present in the naive/pct in-memory path.

#### Known Issues Encountered and Resolved This Week

- **Device-placement bugs** (2 instances, same root cause): this script's execution order (prune on GPU first, quantize afterward in-place) differs from `18_kid_whisper_ptq.py`'s original order (quantize on CPU, single `.to(cuda)` sweep at the end). This exposed two CPU-resident constant tensors (`FP4_TABLE`'s use in `lut_quantize()`, and `per_channel_scale()`'s percentile-branch tensor construction) that were never a problem in the original script's different execution order. Both fixed with explicit device-matching inside the functions themselves, not just at the call site, so the fix holds regardless of future calling context.
- **Theoretical-size calculation bug**: an earlier version derived the "non-prunable, stays-FP16" byte count from a raw `sum(p.numel() for p in model.parameters())`, which silently misses any `model.buffers()` content - fixed by deriving this instead via subtraction from the model's actual measured total size (the same `model_size_gb()` function used for `actual_size_gb`), guaranteeing consistency by construction.
- **Diagnostic false-negative**: the tied-embedding detector initially checked `model.proj_out.weight` *after* quantization had already replaced `proj_out` with a wrapper module lacking a `.weight` attribute - silently reported "intact" via a caught `AttributeError` for exactly the cases it was meant to catch. Fixed by capturing the pointer *before* quantization and comparing against `embed_tokens`' current pointer afterward. Two already-completed results (`fp8_naive@30%`, `fp8_naive@45%`) were patched in place post-hoc (JSON metadata only - `actual_size_gb`, WER, and all other fields were unaffected and did not need re-running).
- **Segfault during a chained `bnb_fp4` run** (second `bnb_fp4` call within one long-running process, 81% through evaluation): dmesg confirmed this was a CPU-side fault inside the Python interpreter itself, not a GPU driver/Xid-level error - consistent with memory corruption surfacing later rather than a hardware/thermal issue. Root cause not fully confirmed, but a related bug was found and fixed regardless (a `transformers.modeling_utils.dispatch_model` monkey-patch was being re-applied and re-wrapped on every `bnb_fp4` call within a chained process rather than patched once). Mitigation: run `bnb_fp4` combinations as standalone process invocations rather than chained together going forward; the retry completed cleanly.

### ✅ Week 16 | CMU Kids Cross-Corpus Validation

**Purpose:** Every result through Week 15 uses MyST as both the fine-tuning source and the evaluation corpus. This week repeats the quantization, Wanda pruning, and combined studies on a second children's-speech corpus, CMU Kids (LDC97S63), to test whether this study's central findings are properties of the compression methods and checkpoints or artifacts of MyST specifically.

**Dataset:** CMU Kids Corpus is a *licensed* dataset, unlike MyST; access for this evaluation was provided through a license held by collaborators at NIT Sikkim (Dr. Hemant Kumar Kathania), who joined this work as co-authors on the resulting paper. 1,614 utterances total, 1,599 after the same ≥3-word filter used throughout this study (Filter 4); mean duration 6.3s. Two properties differ from MyST and are stated explicitly rather than glossed over: (1) CMU Kids is children reading aloud prepared informational passages, not MyST's conversational tutoring dialogue; (2) utterances are evaluated individually, not concatenated into ~30s chunks. Concatenation was deliberately not attempted - CMU Kids' official session/passage metadata (`tables/sentence.tbl`, `tables/transcrp.tbl` in the official LDC distribution) is not present in the export available for this study, and more fundamentally, CMU Kids was recorded as prompted isolated-sentence reading (confirmed via the Lhotse data-loading library's ID-parsing logic: `speaker[0:4] + prompt_code[4:7] + quality_bin[7]`, where the prompt code indexes a corpus-wide table shared across speakers, not a session-relative position) rather than one continuous recording later split into files. Unlike MyST's ≥30s exclusion filter (Filter 5), no duration filter is applied here: that filter's own scope in `preprocess_myst.py` covers train/development only, never test, and CMU Kids' test-time evaluation pipeline (`chunk_length_s=30`) already handles longer utterances correctly.

**Wanda calibration:** unchanged from every prior week - still drawn from MyST's filtered training samples, not CMU-specific. The question being tested is whether a compression decision made using the model's own training-adjacent data generalizes to a new evaluation corpus, not whether compression can be tuned per-corpus; using CMU-specific calibration would answer a different question and break comparability with every MyST-only result in this study, which are all MyST-calibrated themselves. This is also supported by what's known about Wanda's calibration sensitivity more generally: Wanda's importance ranking (`|W_ij| × ||X_j||_2`) is computed once and frozen as a fixed mask, not updated iteratively the way SparseGPT's Hessian-based approach is - and an empirical study across several LLM compression methods found Wanda's downstream sensitivity to calibration data choice, while non-zero, consistently narrower than SparseGPT's (0.6-2.9% for Wanda vs 2.4-4.8% for SparseGPT across the models tested) ([Williams & Aletras, ACL 2024](https://arxiv.org/abs/2311.09755)). This evidence is from text-domain LLM compression, not speech, and the direct MyST-vs-CMU-calibration ablation was not run in this study - so this is a documented reason to expect the difference is modest, not a proven fact for this exact setting.

**Scope:** all 6 fine-tuned checkpoints × 3 study types = 180 results in the initial batch, 100% coverage confirmed (36 quantization-only + 24 Wanda-only at 10-40% + 120 combined); Week 17 adds Wanda at 45% and 50% (12 results) and magnitude pruning at 10-50% (36 results), for 228 CMU results in total. Scripts: `preprocess_cmu_test.py`, `evaluate_baseline_cmu.py`, and `--test_dir`-patched versions of `18_kid_whisper_ptq.py`, `22_wanda_pruning.py`, `24_combined_pruning_quantization.py`.

---

#### Tiny-EN-ours Complete - Quantization, Wanda Pruning, Combined

**Tiny-EN-ours** (FP16 baseline: 37.05%)

**Quantization only:**

| Method | WER% | ΔFP16 | RTF |
|---|---|---|---|
| FP16 | 37.05% | — | 0.0024 |
| INT8 | 37.31% | +0.26% | 0.0024 |
| FP8 | 37.64% | +0.59% | 0.0028 |
| FP4 | 68.67% | +31.62% | 0.0039 |
| BnBFP4 | 52.39% | +15.34% | 0.0030 |
| BnBNF4 | 47.55% | +10.50% | 0.0033 |

**Wanda pruning only:**

| Sparsity | WER% | ΔFP16 |
|---|---|---|
| 0.10 | 38.72% | +1.67% |
| 0.20 | 37.80% | +0.75% |
| 0.30 | 40.05% | +3.00% |
| 0.40 | 60.45% | +23.40% |

**Combined (Wanda pruning + quantization):**

| Sparsity | Method | WER% | ΔFP16 | ΔWandaOnly | Theor.Comb (MB) |
|---|---|---|---|---|---|
| 0.10 | INT8 | 38.72% | +1.67% | +0.00% | 38.2 |
| 0.10 | FP8 | 36.73% | -0.32% | -1.99% | 38.2 |
| 0.10 | FP4 | 70.66% | +33.61% | +31.94% | 22.5 |
| 0.10 | BnBFP4 | 52.74% | +15.69% | +14.02% | 22.5 |
| 0.10 | BnBNF4 | 45.99% | +8.94% | +7.27% | 22.5 |
| 0.10 | *Wanda-only ref* | *38.72%* | — | — | — |
| 0.20 | INT8 | 36.27% | -0.78% | -1.53% | 34.7 |
| 0.20 | FP8 | 37.62% | +0.57% | -0.18% | 34.7 |
| 0.20 | FP4 | 70.56% | +33.51% | +32.76% | 20.8 |
| 0.20 | BnBFP4 | 50.69% | +13.64% | +12.89% | 20.8 |
| 0.20 | BnBNF4 | 42.97% | +5.92% | +5.17% | 20.8 |
| 0.20 | *Wanda-only ref* | *37.80%* | — | — | — |
| 0.30 | INT8 | 41.53% | +4.48% | +1.48% | 31.2 |
| 0.30 | FP8 | 41.46% | +4.41% | +1.41% | 31.2 |
| 0.30 | FP4 | 73.80% | +36.75% | +33.75% | 19.0 |
| 0.30 | BnBFP4 | 47.27% | +10.22% | +7.22% | 19.0 |
| 0.30 | BnBNF4 | 44.52% | +7.47% | +4.47% | 19.0 |
| 0.30 | *Wanda-only ref* | *40.05%* | — | — | — |
| 0.40 | INT8 | 61.21% | +24.16% | +0.76% | 27.8 |
| 0.40 | FP8 | 60.73% | +23.68% | +0.28% | 27.8 |
| 0.40 | FP4 | 148.08% | +111.03% | +87.63% | 17.3 |
| 0.40 | BnBFP4 | 83.46% | +46.41% | +23.01% | 17.3 |
| 0.40 | BnBNF4 | 73.49% | +36.44% | +13.04% | 17.3 |
| 0.40 | *Wanda-only ref* | *60.45%* | — | — | — |

*Interaction classification (ΔWandaOnly):*

| Sparsity | INT8 | FP8 | FP4 | BnBFP4 | BnBNF4 |
|---|---|---|---|---|---|
| 0.10 | Neutral | Synergy | SEVERE compound | Moderate compound | Moderate compound |
| 0.20 | Synergy | Mild synergy | SEVERE compound | Moderate compound | Moderate compound |
| 0.30 | Neutral | Neutral | SEVERE compound | Moderate compound | Moderate compound |
| 0.40 | Neutral | Neutral | SEVERE compound | SEVERE compound | Moderate compound |


#### Tiny-EN-Dutta Complete - Quantization, Wanda Pruning, Combined

**Tiny-EN-Dutta** (FP16 baseline: 32.94%)

**Quantization only:**

| Method | WER% | ΔFP16 | RTF |
|---|---|---|---|
| FP16 | 32.94% | — | 0.0021 |
| INT8 | 29.69% | -3.25% | 0.0025 |
| FP8 | 36.42% | +3.48% | 0.0027 |
| FP4 | 3168.67% | +3135.73% | 0.0335 |
| BnBFP4 | 1006.83% | +973.89% | 0.0167 |
| BnBNF4 | 125.69% | +92.75% | 0.0044 |

**Wanda pruning only:**

| Sparsity | WER% | ΔFP16 |
|---|---|---|
| 0.10 | 29.32% | -3.62% |
| 0.20 | 35.04% | +2.10% |
| 0.30 | 41.98% | +9.04% |
| 0.40 | 51.23% | +18.29% |

**Combined (Wanda pruning + quantization):**

| Sparsity | Method | WER% | ΔFP16 | ΔWandaOnly | Theor.Comb (MB) |
|---|---|---|---|---|---|
| 0.10 | INT8 | 29.83% | -3.11% | +0.51% | 38.2 |
| 0.10 | FP8 | 32.82% | -0.12% | +3.50% | 38.2 |
| 0.10 | FP4 | 3389.73% | +3356.79% | +3360.41% | 22.5 |
| 0.10 | BnBFP4 | 1300.30% | +1267.36% | +1270.98% | 22.5 |
| 0.10 | BnBNF4 | 106.98% | +74.04% | +77.66% | 22.5 |
| 0.10 | *Wanda-only ref* | *29.32%* | — | — | — |
| 0.20 | INT8 | 35.23% | +2.29% | +0.19% | 34.7 |
| 0.20 | FP8 | 26.58% | -6.36% | -8.46% | 34.7 |
| 0.20 | FP4 | 3591.81% | +3558.87% | +3556.77% | 20.8 |
| 0.20 | BnBFP4 | 2014.23% | +1981.29% | +1979.19% | 20.8 |
| 0.20 | BnBNF4 | 105.46% | +72.52% | +70.42% | 20.8 |
| 0.20 | *Wanda-only ref* | *35.04%* | — | — | — |
| 0.30 | INT8 | 46.76% | +13.82% | +4.78% | 31.2 |
| 0.30 | FP8 | 42.59% | +9.65% | +0.61% | 31.2 |
| 0.30 | FP4 | 3400.39% | +3367.45% | +3358.41% | 19.0 |
| 0.30 | BnBFP4 | 1118.29% | +1085.35% | +1076.31% | 19.0 |
| 0.30 | BnBNF4 | 90.83% | +57.89% | +48.85% | 19.0 |
| 0.30 | *Wanda-only ref* | *41.98%* | — | — | — |
| 0.40 | INT8 | 72.87% | +39.93% | +21.64% | 27.8 |
| 0.40 | FP8 | 64.50% | +31.56% | +13.27% | 27.8 |
| 0.40 | FP4 | 3875.57% | +3842.63% | +3824.34% | 17.3 |
| 0.40 | BnBFP4 | 2485.84% | +2452.90% | +2434.61% | 17.3 |
| 0.40 | BnBNF4 | 120.36% | +87.42% | +69.13% | 17.3 |
| 0.40 | *Wanda-only ref* | *51.23%* | — | — | — |

*Interaction classification (ΔWandaOnly):*

| Sparsity | INT8 | FP8 | FP4 | BnBFP4 | BnBNF4 |
|---|---|---|---|---|---|
| 0.10 | Neutral | Moderate compound | SEVERE compound | SEVERE compound | SEVERE compound |
| 0.20 | Neutral | Synergy | SEVERE compound | SEVERE compound | SEVERE compound |
| 0.30 | Moderate compound | Neutral | SEVERE compound | SEVERE compound | SEVERE compound |
| 0.40 | SEVERE compound | Moderate compound | SEVERE compound | SEVERE compound | SEVERE compound |


#### Base-EN-ours Complete - Quantization, Wanda Pruning, Combined

**Base-EN-ours** (FP16 baseline: 32.12%)

**Quantization only:**

| Method | WER% | ΔFP16 | RTF |
|---|---|---|---|
| FP16 | 32.12% | — | 0.0035 |
| INT8 | 38.01% | +5.89% | 0.0042 |
| FP8 | 32.71% | +0.59% | 0.0041 |
| FP4 | 90.76% | +58.64% | 0.0085 |
| BnBFP4 | 35.39% | +3.27% | 0.0042 |
| BnBNF4 | 40.17% | +8.05% | 0.0043 |

**Wanda pruning only:**

| Sparsity | WER% | ΔFP16 |
|---|---|---|
| 0.10 | 33.47% | +1.35% |
| 0.20 | 28.62% | -3.50% |
| 0.30 | 34.10% | +1.98% |
| 0.40 | 38.61% | +6.49% |

**Combined (Wanda pruning + quantization):**

| Sparsity | Method | WER% | ΔFP16 | ΔWandaOnly | Theor.Comb (MB) |
|---|---|---|---|---|---|
| 0.10 | INT8 | 36.98% | +4.86% | +3.51% | 72.8 |
| 0.10 | FP8 | 31.88% | -0.24% | -1.59% | 72.8 |
| 0.10 | FP4 | 105.46% | +73.34% | +71.99% | 42.5 |
| 0.10 | BnBFP4 | 35.51% | +3.39% | +2.04% | 42.5 |
| 0.10 | BnBNF4 | 42.67% | +10.55% | +9.20% | 42.5 |
| 0.10 | *Wanda-only ref* | *33.47%* | — | — | — |
| 0.20 | INT8 | 32.02% | -0.10% | +3.40% | 66.2 |
| 0.20 | FP8 | 33.43% | +1.31% | +4.81% | 66.2 |
| 0.20 | FP4 | 91.49% | +59.37% | +62.87% | 39.2 |
| 0.20 | BnBFP4 | 36.05% | +3.93% | +7.43% | 39.2 |
| 0.20 | BnBNF4 | 35.16% | +3.04% | +6.54% | 39.2 |
| 0.20 | *Wanda-only ref* | *28.62%* | — | — | — |
| 0.30 | INT8 | 39.22% | +7.10% | +5.12% | 59.4 |
| 0.30 | FP8 | 39.84% | +7.72% | +5.74% | 59.4 |
| 0.30 | FP4 | 61.80% | +29.68% | +27.70% | 35.8 |
| 0.30 | BnBFP4 | 37.80% | +5.68% | +3.70% | 35.8 |
| 0.30 | BnBNF4 | 44.05% | +11.93% | +9.95% | 35.8 |
| 0.30 | *Wanda-only ref* | *34.10%* | — | — | — |
| 0.40 | INT8 | 38.63% | +6.51% | +0.02% | 52.7 |
| 0.40 | FP8 | 38.74% | +6.62% | +0.13% | 52.7 |
| 0.40 | FP4 | 94.14% | +62.02% | +55.53% | 32.5 |
| 0.40 | BnBFP4 | 50.08% | +17.96% | +11.47% | 32.5 |
| 0.40 | BnBNF4 | 55.76% | +23.64% | +17.15% | 32.5 |
| 0.40 | *Wanda-only ref* | *38.61%* | — | — | — |

*Interaction classification (ΔWandaOnly):*

| Sparsity | INT8 | FP8 | FP4 | BnBFP4 | BnBNF4 |
|---|---|---|---|---|---|
| 0.10 | Moderate compound | Synergy | SEVERE compound | Moderate compound | Moderate compound |
| 0.20 | Moderate compound | Moderate compound | SEVERE compound | Moderate compound | Moderate compound |
| 0.30 | Moderate compound | Moderate compound | SEVERE compound | Moderate compound | Moderate compound |
| 0.40 | Neutral | Neutral | SEVERE compound | Moderate compound | Moderate compound |


#### Small-EN Complete - Quantization, Wanda Pruning, Combined

**Small-EN** (FP16 baseline: 18.80%)

**Quantization only:**

| Method | WER% | ΔFP16 | RTF |
|---|---|---|---|
| FP16 | 18.80% | — | 0.0055 |
| INT8 | 18.37% | -0.43% | 0.0062 |
| FP8 | 18.63% | -0.17% | 0.0062 |
| FP4 | 68.53% | +49.73% | 0.0126 |
| BnBFP4 | 16.07% | -2.73% | 0.0057 |
| BnBNF4 | 16.47% | -2.33% | 0.0057 |

**Wanda pruning only:**

| Sparsity | WER% | ΔFP16 |
|---|---|---|
| 0.10 | 16.80% | -2.00% |
| 0.20 | 22.44% | +3.64% |
| 0.30 | 19.47% | +0.67% |
| 0.40 | 20.06% | +1.26% |

**Combined (Wanda pruning + quantization):**

| Sparsity | Method | WER% | ΔFP16 | ΔWandaOnly | Theor.Comb (MB) |
|---|---|---|---|---|---|
| 0.10 | INT8 | 16.98% | -1.82% | +0.18% | 239.8 |
| 0.10 | FP8 | 19.18% | +0.38% | +2.38% | 239.8 |
| 0.10 | FP4 | 64.90% | +46.10% | +48.10% | 137.6 |
| 0.10 | BnBFP4 | 16.24% | -2.56% | -0.56% | 137.6 |
| 0.10 | BnBNF4 | 17.71% | -1.09% | +0.91% | 137.6 |
| 0.10 | *Wanda-only ref* | *16.80%* | — | — | — |
| 0.20 | INT8 | 20.76% | +1.96% | -1.68% | 217.2 |
| 0.20 | FP8 | 16.08% | -2.72% | -6.36% | 217.2 |
| 0.20 | FP4 | 55.39% | +36.59% | +32.95% | 126.3 |
| 0.20 | BnBFP4 | 16.41% | -2.39% | -6.03% | 126.3 |
| 0.20 | BnBNF4 | 19.56% | +0.76% | -2.88% | 126.3 |
| 0.20 | *Wanda-only ref* | *22.44%* | — | — | — |
| 0.30 | INT8 | 19.55% | +0.75% | +0.08% | 194.5 |
| 0.30 | FP8 | 19.40% | +0.60% | -0.07% | 194.5 |
| 0.30 | FP4 | 43.32% | +24.52% | +23.85% | 115.0 |
| 0.30 | BnBFP4 | 16.17% | -2.63% | -3.30% | 115.0 |
| 0.30 | BnBNF4 | 20.94% | +2.14% | +1.47% | 115.0 |
| 0.30 | *Wanda-only ref* | *19.47%* | — | — | — |
| 0.40 | INT8 | 19.99% | +1.19% | -0.07% | 171.7 |
| 0.40 | FP8 | 22.36% | +3.56% | +2.30% | 171.7 |
| 0.40 | FP4 | 29.87% | +11.07% | +9.81% | 103.6 |
| 0.40 | BnBFP4 | 16.35% | -2.45% | -3.71% | 103.6 |
| 0.40 | BnBNF4 | 22.48% | +3.68% | +2.42% | 103.6 |
| 0.40 | *Wanda-only ref* | *20.06%* | — | — | — |

*Interaction classification (ΔWandaOnly):*

| Sparsity | INT8 | FP8 | FP4 | BnBFP4 | BnBNF4 |
|---|---|---|---|---|---|
| 0.10 | Neutral | Moderate compound | SEVERE compound | Mild synergy | Neutral |
| 0.20 | Synergy | Synergy | SEVERE compound | Synergy | Synergy |
| 0.30 | Neutral | Mild synergy | SEVERE compound | Synergy | Neutral |
| 0.40 | Mild synergy | Moderate compound | Moderate compound | Synergy | Moderate compound |


#### Small-multilingual Complete - Quantization, Wanda Pruning, Combined

**Small-multilingual** (FP16 baseline: 37.83%)

**Quantization only:**

| Method | WER% | ΔFP16 | RTF |
|---|---|---|---|
| FP16 | 37.83% | — | 0.0099 |
| INT8 | 42.82% | +4.99% | 0.0124 |
| FP8 | 38.20% | +0.37% | 0.0114 |
| FP4 | 33.94% | -3.89% | 0.0142 |
| BnBFP4 | 30.26% | -7.57% | 0.0090 |
| BnBNF4 | 32.40% | -5.43% | 0.0107 |

**Wanda pruning only:**

| Sparsity | WER% | ΔFP16 |
|---|---|---|
| 0.10 | 33.02% | -4.81% |
| 0.20 | 24.67% | -13.16% |
| 0.30 | 29.42% | -8.41% |
| 0.40 | 31.30% | -6.53% |

**Combined (Wanda pruning + quantization):**

| Sparsity | Method | WER% | ΔFP16 | ΔWandaOnly | Theor.Comb (MB) |
|---|---|---|---|---|---|
| 0.10 | INT8 | 36.16% | -1.67% | +3.14% | 239.9 |
| 0.10 | FP8 | 34.76% | -3.07% | +1.74% | 239.9 |
| 0.10 | FP4 | 35.94% | -1.89% | +2.92% | 137.7 |
| 0.10 | BnBFP4 | 28.11% | -9.72% | -4.91% | 137.7 |
| 0.10 | BnBNF4 | 31.36% | -6.47% | -1.66% | 137.7 |
| 0.10 | *Wanda-only ref* | *33.02%* | — | — | — |
| 0.20 | INT8 | 30.58% | -7.25% | +5.91% | 217.2 |
| 0.20 | FP8 | 24.28% | -13.55% | -0.39% | 217.2 |
| 0.20 | FP4 | 32.26% | -5.57% | +7.59% | 126.4 |
| 0.20 | BnBFP4 | 27.83% | -10.00% | +3.16% | 126.4 |
| 0.20 | BnBNF4 | 27.69% | -10.14% | +3.02% | 126.4 |
| 0.20 | *Wanda-only ref* | *24.67%* | — | — | — |
| 0.30 | INT8 | 29.95% | -7.88% | +0.53% | 194.5 |
| 0.30 | FP8 | 29.87% | -7.96% | +0.45% | 194.5 |
| 0.30 | FP4 | 39.12% | +1.29% | +9.70% | 115.0 |
| 0.30 | BnBFP4 | 28.38% | -9.45% | -1.04% | 115.0 |
| 0.30 | BnBNF4 | 30.48% | -7.35% | +1.06% | 115.0 |
| 0.30 | *Wanda-only ref* | *29.42%* | — | — | — |
| 0.40 | INT8 | 39.56% | +1.73% | +8.26% | 171.7 |
| 0.40 | FP8 | 33.28% | -4.55% | +1.98% | 171.7 |
| 0.40 | FP4 | 44.30% | +6.47% | +13.00% | 103.6 |
| 0.40 | BnBFP4 | 31.13% | -6.70% | -0.17% | 103.6 |
| 0.40 | BnBNF4 | 37.43% | -0.40% | +6.13% | 103.6 |
| 0.40 | *Wanda-only ref* | *31.30%* | — | — | — |

*Interaction classification (ΔWandaOnly):*

| Sparsity | INT8 | FP8 | FP4 | BnBFP4 | BnBNF4 |
|---|---|---|---|---|---|
| 0.10 | Moderate compound | Neutral | Moderate compound | Synergy | Synergy |
| 0.20 | Moderate compound | Mild synergy | Moderate compound | Moderate compound | Moderate compound |
| 0.30 | Neutral | Neutral | Moderate compound | Synergy | Neutral |
| 0.40 | Moderate compound | Neutral | Moderate compound | Mild synergy | Moderate compound |


#### Medium-EN Complete - Quantization, Wanda Pruning, Combined

**Medium-EN** (FP16 baseline: 21.97%)

**Quantization only:**

| Method | WER% | ΔFP16 | RTF |
|---|---|---|---|
| FP16 | 21.97% | — | 0.0200 |
| INT8 | 22.01% | +0.04% | 0.0228 |
| FP8 | 14.98% | -6.99% | 0.0266 |
| FP4 | 18.78% | -3.19% | 0.0253 |
| BnBFP4 | 17.96% | -4.01% | 0.0211 |
| BnBNF4 | 25.39% | +3.42% | 0.0219 |

**Wanda pruning only:**

| Sparsity | WER% | ΔFP16 |
|---|---|---|
| 0.10 | 17.30% | -4.67% |
| 0.20 | 19.53% | -2.44% |
| 0.30 | 22.16% | +0.19% |
| 0.40 | 16.61% | -5.36% |

**Combined (Wanda pruning + quantization):**

| Sparsity | Method | WER% | ΔFP16 | ΔWandaOnly | Theor.Comb (MB) |
|---|---|---|---|---|---|
| 0.10 | INT8 | 20.64% | -1.33% | +3.34% | 752.5 |
| 0.10 | FP8 | 17.17% | -4.80% | -0.13% | 752.5 |
| 0.10 | FP4 | 19.55% | -2.42% | +2.25% | 427.2 |
| 0.10 | BnBFP4 | 18.38% | -3.59% | +1.08% | 427.2 |
| 0.10 | BnBNF4 | 22.61% | +0.64% | +5.31% | 427.2 |
| 0.10 | *Wanda-only ref* | *17.30%* | — | — | — |
| 0.20 | INT8 | 19.25% | -2.72% | -0.28% | 680.4 |
| 0.20 | FP8 | 18.41% | -3.56% | -1.12% | 680.4 |
| 0.20 | FP4 | 17.44% | -4.53% | -2.09% | 391.2 |
| 0.20 | BnBFP4 | 17.79% | -4.18% | -1.74% | 391.2 |
| 0.20 | BnBNF4 | 19.14% | -2.83% | -0.39% | 391.2 |
| 0.20 | *Wanda-only ref* | *19.53%* | — | — | — |
| 0.30 | INT8 | 22.17% | +0.20% | +0.01% | 607.8 |
| 0.30 | FP8 | 15.82% | -6.15% | -6.34% | 607.8 |
| 0.30 | FP4 | 16.04% | -5.93% | -6.12% | 354.9 |
| 0.30 | BnBFP4 | 17.67% | -4.30% | -4.49% | 354.9 |
| 0.30 | BnBNF4 | 16.45% | -5.52% | -5.71% | 354.9 |
| 0.30 | *Wanda-only ref* | *22.16%* | — | — | — |
| 0.40 | INT8 | 16.55% | -5.42% | -0.06% | 535.8 |
| 0.40 | FP8 | 15.04% | -6.93% | -1.57% | 535.8 |
| 0.40 | FP4 | 15.93% | -6.04% | -0.68% | 318.9 |
| 0.40 | BnBFP4 | 17.25% | -4.72% | +0.64% | 318.9 |
| 0.40 | BnBNF4 | 15.81% | -6.16% | -0.80% | 318.9 |
| 0.40 | *Wanda-only ref* | *16.61%* | — | — | — |

*Interaction classification (ΔWandaOnly):*

| Sparsity | INT8 | FP8 | FP4 | BnBFP4 | BnBNF4 |
|---|---|---|---|---|---|
| 0.10 | Moderate compound | Mild synergy | Moderate compound | Neutral | Moderate compound |
| 0.20 | Mild synergy | Synergy | Synergy | Synergy | Mild synergy |
| 0.30 | Neutral | Synergy | Synergy | Synergy | Synergy |
| 0.40 | Mild synergy | Synergy | Mild synergy | Neutral | Mild synergy |

#### Week 16 Key Findings

1. **The training-recipe reversal replicates and sharpens.** Tiny-EN-ours vs Tiny-EN-Dutta (confirmed identical at 37.76M params and architecture by direct inspection of both loaded checkpoints - see the parameter-count correction note below) diverge dramatically under FP4-family quantization on CMU: Tiny-EN-Dutta reaches 3168.67% WER under FP4 naive and 1006.83% under BnB FP4, against 68.67%/52.39% for Tiny-EN-ours. Manual inspection of the prediction files identifies the mechanism directly: a sharp rise in decoder repetition-loop failures (e.g. "the and the and the...") rather than uniformly worse transcription. Counting predictions >30 characters longer than their reference (post-normalization) as a repetition-loop proxy: both checkpoints sit at a similar ~1% failure rate under FP16 (1.25% ours, 0.81% Dutta), and Tiny-EN-ours barely moves under FP4-family methods (1.13-1.75%), but Tiny-EN-Dutta's rate explodes to 26.89% (BnB FP4) and 71.17% (FP4 naive). FP4-family quantization does not uniformly degrade Dutta's checkpoint so much as dramatically amplify a decoder-termination failure mode already latent in both checkpoints under FP16.

2. **INT8 recipe safety on CMU: raw differences exceed 2 pp in 5 of 12 comparisons, but nearly all of the excess is a few looping outputs.** On MyST (Week 15), INT8 naive on top of Wanda adds more than 2 pp over Wanda-only in none of the 36 comparisons across the six checkpoints (largest +1.29 pp, Tiny-EN-Dutta at 40%). On CMU, restricted to the three sub-244M checkpoints where this recipe is recommended, 5 of 12 INT8 comparisons exceed 2 pp on raw WER (Tiny-EN-Dutta at 30% and 40%; Base-EN-ours at 10%, 20%, 30%; the largest is +21.64 pp), while all 12 corresponding FP4 combinations compound severely. The Week 17 audit shows the INT8 excess is mostly 1 to 5 additional utterances that loop (the +21.64 pp case is 5 extra looping outputs, about 0.3% of utterances): after subtracting their estimated contribution only 1 of 12 remains above 2 pp (Tiny-EN-Dutta at 40%, +2.53 pp). INT8 still produces more looping outputs than Wanda alone in 12 of 24 comparisons and fewer in 2 (two-sided sign test p = 0.013; the comparisons are not independent), so the supportable statement is that INT8 leaves accuracy on ordinary utterances essentially unchanged and occasionally adds a looping output. See Week 17.

3. **Grid preference (FP4 vs NF4) on CMU: the Base-EN-ours reversal is not supported once looping outputs are accounted for.** On MyST (Weeks 8-10), NF4 beats FP4 below 244M (Tiny-EN-ours by 3.90 pp, Base-EN-ours by 2.92 pp, Tiny-EN-Dutta by 44.41 pp) and FP4 narrowly wins at Small-EN and Medium-EN (0.13 and 0.26 pp). On CMU the raw figures first appeared to flip Base-EN-ours (35.39% FP4 vs 40.17% NF4, FP4 ahead by 4.78 pp) and Medium-EN (FP4 ahead by 7.43 pp); after adjustment the gaps are 0.10 pp (NF4 ahead) and 0.28 pp, i.e. ties. NF4's advantage holds for both Tiny checkpoints (4.84 pp raw and 4.87 pp adjusted for Tiny-EN-ours; 881.14 pp raw and 17.98 pp adjusted for Tiny-EN-Dutta). What does not carry over is NF4's 2.92 pp margin for Base-EN-ours, which is absent on CMU. See Week 17.

4. **Parameter-count correction:** direct verification (loading both checkpoints fresh and comparing `sum(p.numel())` plus full architecture config) confirmed Tiny-EN-ours and Tiny-EN-Dutta are *exactly* parameter-for-parameter identical at 37,760,256 params each (encoder_layers=4, decoder_layers=4, d_model=384, 6 attention heads), not merely "within 3%" as approximated in earlier weeks (37.4M/36.4M). The earlier approximate figures have been corrected in place wherever they appeared in this log (e.g. the Week 11-14 magnitude-pruning synthesis table); all "architecturally identical" claims from Weeks 8-15 are strengthened by this exact match.

**Overall:** the pruning findings replicate on CMU (Week 17): collapse onset is identical on both corpora for all six checkpoints, the Base-EN-ours vs Tiny-EN-ours reversal under magnitude pruning reappears at 40% and 45%, and Wanda removes it. The training-recipe reversal replicates and sharpens into a specific mechanism (Tiny-EN-Dutta under FP4). Two findings that first looked like corpus differences, INT8 compounding and the FP4/NF4 flip, are largely produced by CMU's short utterances amplifying a few looping outputs, a property of the test set and not of the compression methods. This is consistent with the study's broader theme across all weeks: single-scale and single-corpus compression claims (and small differences on a short-utterance corpus) need checking before being trusted as general facts.

---


### ✅ Week 17 | CMU Kids: Magnitude Pruning, Extended Wanda, and Outlier Audit

**Purpose:** Week 16 repeated the quantization, Wanda (10-40%), and combined studies on the CMU Kids corpus [20]. This week completes the pruning side of that cross-corpus comparison, then audits every CMU result for sensitivity to a small number of very long outputs. The audit changes how two Week 16 findings (INT8 compounding, FP4 vs NF4 grid preference) are stated; the corrected statements replace the originals in the Week 16 Key Findings above.

**Scope:** magnitude pruning at 10/20/30/40/45/50% for all 6 fine-tuned checkpoints (36 results) and Wanda pruning at 45% and 50% (12 results) on the CMU Kids test set. The CMU total is now **228 results** = 36 quantization-only + 36 Wanda-only (10-50%) + 36 magnitude (10-50%) + 120 combined (Wanda 10-40%). One configuration (Tiny-EN-ours, INT8 naive + Wanda at 30%) exists as two runs made on different days and gave the identical WER of 41.53% both times, so the pipeline, including Wanda's calibration sampling, is reproducible.

**Protocol (unchanged from Week 16):** CMU Kids test utterances are evaluated individually (1,599 utterances after the 3-word minimum filter, mean duration 6.3 s, mean reference length 8 words); Wanda calibration is taken from MyST training samples (256 samples) [24]; magnitude pruning uses a per-layer threshold [25]; Wanda ranks weights by |weight| x input-activation norm [26]. Scripts: `21_magnitude_pruning_PATCHED.py` (script 21 plus `--test_dir` and `--corpus_tag`, so CMU results are tagged and never mixed with MyST; the pruning functions are byte-identical to the original), `aggregate_cmu_magnitude.py`, and `cmu_outlier_audit.py`.

#### Magnitude Pruning on CMU Kids (WER %)

| Checkpoint | 10% | 20% | 30% | 40% | 45% | 50% |
|---|---|---|---|---|---|---|
| Tiny-EN-ours | 39.20% | 39.83% | 55.18% | 185.85% | 1095.33% | 1657.11% |
| Tiny-EN-Dutta | 29.75% | 92.88% | 2577.08% | 1530.49% | 2935.89% | 947.84% |
| Base-EN-ours | 34.36% | 33.76% | 47.18% | 369.53% | 2842.98% | 1770.67% |
| Small-EN | 17.27% | 18.80% | 16.63% | 19.20% | 28.33% | 352.95% |
| Small-multilingual | 33.93% | 32.60% | 29.30% | 48.68% | 483.11% | 1363.43% |
| Medium-EN | 20.10% | 24.14% | 22.40% | 71.70% | 844.89% | 100.00% |

#### Wanda Pruning on CMU Kids, 10-50% (WER %)

| Checkpoint | 10% | 20% | 30% | 40% | 45% | 50% |
|---|---|---|---|---|---|---|
| Tiny-EN-ours | 38.72% | 37.80% | 40.05% | 60.45% | 83.36% | 174.82% |
| Tiny-EN-Dutta | 29.32% | 35.04% | 41.98% | 51.23% | 46.74% | 356.59% |
| Base-EN-ours | 33.47% | 28.62% | 34.10% | 38.61% | 44.59% | 61.82% |
| Small-EN | 16.80% | 22.44% | 19.47% | 20.06% | 18.23% | 32.46% |
| Small-multilingual | 33.02% | 24.67% | 29.42% | 31.30% | 50.95% | 62.71% |
| Medium-EN | 17.30% | 19.53% | 22.16% | 16.61% | 19.70% | 16.68% |

#### Cross-Corpus Comparison with MyST

**Collapse onset is identical on both corpora for all six checkpoints** (first sparsity at which magnitude pruning gives WER above 100%) [25]:

| Checkpoint | MyST | CMU Kids |
|---|---|---|
| Tiny-EN-Dutta | 30% | 30% |
| Tiny-EN-ours | 40% | 40% |
| Base-EN-ours | 40% | 40% |
| Small-multilingual | 45% | 45% |
| Medium-EN | 45% | 45% |
| Small-EN | 50% | 50% |

**Size reversal under magnitude pruning replicates** (Base-EN-ours is worse than Tiny-EN-ours at 40%, 45%, and 50% on both corpora; the 50% margin on CMU is thin, 1770.67% vs 1657.11%):

| Sparsity | MyST Tiny-EN-ours | MyST Base-EN-ours | CMU Tiny-EN-ours | CMU Base-EN-ours |
|---|---|---|---|---|
| 10% | 14.21% | 11.81% | 39.20% | 34.36% |
| 20% | 14.17% | 12.63% | 39.83% | 33.76% |
| 30% | 21.27% | 14.24% | 55.18% | 47.18% |
| 40% | 146.23% | 349.83% | 185.85% | 369.53% |
| 45% | 395.55% | 750.64% | 1095.33% | 2842.98% |
| 50% | 421.55% | 731.20% | 1657.11% | 1770.67% |

**Wanda removes the reversal on both corpora** (Base-EN-ours is below Tiny-EN-ours at every one of the six levels) [26]:

| Sparsity | MyST Tiny-EN-ours | MyST Base-EN-ours | CMU Tiny-EN-ours | CMU Base-EN-ours |
|---|---|---|---|---|
| 10% | 14.73% | 11.62% | 38.72% | 33.47% |
| 20% | 14.16% | 11.81% | 37.80% | 28.62% |
| 30% | 15.07% | 12.49% | 40.05% | 34.10% |
| 40% | 22.56% | 14.62% | 60.45% | 38.61% |
| 45% | 36.75% | 18.33% | 83.36% | 44.59% |
| 50% | 114.12% | 26.65% | 174.82% | 61.82% |

- **Wanda vs magnitude on CMU:** Wanda gives the lower WER in 32 of 36 checkpoint-sparsity pairs, and in all 12 pairs at 45% and 50% (margins from 10.10 to 2,889.15 pp). The four pairs where magnitude pruning is lower are Small-EN at 20%, 30%, 40% (by 3.64, 2.84, 0.86 pp) and Small-multilingual at 30% (by 0.12 pp). Wanda helps where magnitude pruning breaks the model and makes no measurable difference where it does not.
- **Wanda cliff on CMU:** only the two Tiny checkpoints exceed 100% WER by 50% sparsity (Tiny-EN-ours 174.82%, Tiny-EN-Dutta 356.59%); the other four stay at or below 62.71%. On MyST the same two checkpoints also first exceed 100% at 50% (114.12% and 127.63%).
- **Medium-EN at 50% magnitude sparsity** scores exactly 100.00% on CMU: every one of the 1,599 predictions is empty (mean predicted length 0 words), the silent failure also seen on MyST (99.99%).
- **In the collapsed regime, WER is close to output length divided by reference length.** At 45% magnitude sparsity, Tiny-EN-ours emits about 88 words per utterance and Base-EN-ours about 230 against 8 reference words (about 11 and 29 times the reference length; measured WER 1095.33% and 2842.98%; lengths computed on the mismatch files, 1,577 and 1,583 of 1,599 utterances). The longest outputs reach 446 and 499 words. Corpus WER in this regime therefore mostly reflects how many utterances loop, not how badly each one fails; a looping hallucination of this kind is the failure documented for Whisper in [21].

#### Outlier Audit of the CMU Results

**Why it is needed:** CMU Kids test utterances average 8 reference words, so the 1,599 utterances contain only about 12,800 reference words. One utterance that loops to the decoder's length limit (about 450 words) adds up to about 3.5 pp to corpus WER, larger than the 2 pp threshold used elsewhere in this study. `cmu_outlier_audit.py` pairs each CMU result with its predictions file and reports, per run: `n_long` (predictions longer than 50 words), `excess_pp` (excess words in those predictions divided by total reference words) and `wer_adj` = WER - excess_pp. The adjusted value is an **estimate** (raw word counts, insertion excess only, and a 50-word threshold that can miss shorter loops); raw WER remains the reported metric, and the adjusted value is used only to judge whether a difference between two runs is attributable to a few utterances.

**FP16 baselines on CMU Kids:**

| Checkpoint | MyST FP16 | CMU raw | Long outputs | Excess (pp) | CMU adjusted |
|---|---|---|---|---|---|
| Tiny-EN-ours | 14.53% | 37.05% | 1 | 0.95 | 36.10% |
| Tiny-EN-Dutta | 12.06% | 32.94% | 2 | 6.90 | 26.04% |
| Base-EN-ours | 11.91% | 32.12% | 2 | 3.89 | 28.23% |
| Small-EN | 9.16% | 18.80% | 1 | 2.73 | 16.07% |
| Small-multilingual | 9.91% | 37.83% | 8 | 18.28 | 19.55% |
| Medium-EN | 8.94% | 21.97% | 2 | 6.97 | 15.00% |

Long outputs are a large share of several baselines: 48% of Small-multilingual's 37.83% (8 outputs), 32% of Medium-EN's 21.97%, 21% of Tiny-EN-Dutta's 32.94%. This explains why lightly pruned models sometimes score well below their own FP16 baseline (for example Small-multilingual with Wanda at 20% reaches 24.67% against 37.83%; that pruned run has 2 long outputs against 8 in the baseline). Changes relative to FP16 on CMU are therefore not used as evidence; comparisons are made between compressed variants.

**INT8 naive + Wanda vs Wanda-only:** raw differences exceed 2 pp in 5 of 12 comparisons for the three sub-244M checkpoints (9 of 24 across all six). After adjustment 1 of 12 (1 of 24) remains:

| Checkpoint | Sparsity | Wanda-only | INT8+Wanda | Raw diff (pp) | Adjusted diff (pp) | Extra long outputs |
|---|---|---|---|---|---|---|
| Tiny-EN-Dutta | 30% | 41.98% | 46.76% | +4.78 | +0.21 | 2 |
| Tiny-EN-Dutta | 40% | 51.23% | 72.87% | +21.64 | +2.53 | 5 |
| Base-EN-ours | 10% | 33.47% | 36.98% | +3.51 | +0.08 | 1 |
| Base-EN-ours | 20% | 28.62% | 32.02% | +3.40 | +0.00 | 1 |
| Base-EN-ours | 30% | 34.10% | 39.22% | +5.12 | +0.24 | 3 |

The largest raw increase (Tiny-EN-Dutta, 40%, +21.64 pp) is 5 additional looping outputs (0.3% of the utterances), about 3.8 pp each. INT8 + Wanda nevertheless produces more long outputs than Wanda alone in 12 of the 24 comparisons and fewer in 2 (10 tied; two-sided sign test p = 0.013; the 24 comparisons reuse the same checkpoints and utterances, so the p-value is suggestive only). On MyST the same comparison exceeds 2 pp in none of the 36 cases across the six checkpoints (largest +1.29 pp, Tiny-EN-Dutta at 40%).

**BnB-FP4 vs BnB-NF4 on CMU** (gap = NF4 minus FP4, so a negative gap means NF4 is better; long outputs listed as FP4/NF4):

| Checkpoint | FP4 raw | NF4 raw | Gap (pp) | Long outputs | FP4 adjusted | NF4 adjusted | Adjusted gap (pp) |
|---|---|---|---|---|---|---|---|
| Tiny-EN-ours | 52.39% | 47.55% | -4.84 | 3/5 | 45.05% | 40.17% | -4.87 |
| Tiny-EN-Dutta | 1006.83% | 125.69% | -881.14 | 410/34 | 49.02% | 31.04% | -17.98 |
| Base-EN-ours | 35.39% | 40.17% | +4.78 | 4/3 | 29.99% | 29.89% | -0.10 |
| Small-EN | 16.07% | 16.47% | +0.40 | 0/0 | 16.07% | 16.47% | +0.40 |
| Small-multilingual | 30.26% | 32.40% | +2.14 | 6/8 | 19.65% | 20.18% | +0.53 |
| Medium-EN | 17.96% | 25.39% | +7.43 | 3/3 | 15.27% | 14.99% | -0.28 |

NF4's advantage holds for both Tiny checkpoints. The raw CMU figures appeared to reverse the MyST result for Base-EN-ours (FP4 ahead by 4.78 pp) and Medium-EN (7.43 pp), but the adjusted gaps are 0.10 and 0.28 pp, i.e. ties. The Tiny-EN-Dutta collapse under FP4 is not an outlier effect: BnB-FP4 produces 410 long outputs (25.6% of the test set) against 3 for Tiny-EN-ours, and NF4 stays ahead by 17.98 pp after adjustment.

#### Week 17 Key Findings

1. **Collapse onset under magnitude pruning is identical on MyST and CMU Kids for all six checkpoints** (Tiny-EN-Dutta 30%, Tiny-EN-ours and Base-EN-ours 40%, Small-multilingual and Medium-EN 45%, Small-EN 50%) [25].
2. **The Base-EN-ours vs Tiny-EN-ours size reversal under magnitude pruning replicates on CMU** (40% and 45%; thin at 50%), and **Wanda removes it on both corpora** at every sparsity tested [26].
3. **Wanda beats magnitude pruning wherever magnitude pruning collapses** (12 of 12 pairs at 45% and 50%, 32 of 36 overall); the four exceptions are all Small-EN or Small-multilingual at light sparsity, by at most 3.64 pp.
4. **CMU FP16 baselines are inflated by a few looping outputs** (Small-multilingual: 8 outputs account for 18.28 of its 37.83 points). After adjustment the baselines run from 36.10% (Tiny-EN-ours) to 15.00% (Medium-EN).
5. **INT8 "compounding" on CMU is mostly 1 to 5 extra looping outputs.** Raw 5 of 12 falls to 1 of 12 after adjustment (Tiny-EN-Dutta at 40%, +2.53 pp); INT8 still adds long outputs more often than not (12 of 24 vs 2).
6. **The FP4 vs NF4 flip for Base-EN-ours on CMU is not supported:** the adjusted gap is 0.10 pp. NF4's 2.92 pp advantage for Base-EN-ours on MyST does not appear on CMU, where the two are tied.
7. **The Tiny-EN-Dutta FP4 collapse is a large effect on both corpora** (MyST BnB-FP4 58.82% vs 20.50% for Tiny-EN-ours, FP4 naive 287.25% vs 30.96%; CMU 1006.83% vs 52.39% and 3168.67% vs 68.67%).
8. **Methodological point:** on a test set of short utterances, corpus WER is dominated by a handful of hallucinated outputs whenever a compressed model loops; thresholds of a few pp taken from a longer-utterance corpus do not transfer, while large effects (pruning cliffs, the FP4 collapse) are unaffected.

### ✅ Week 18 | CMU Kids: Training on CMU and Repeating the Compression Study

**Purpose:** Weeks 16 and 17 evaluated MyST-trained checkpoints on CMU Kids [20], so every CMU number mixed a domain gap with the effect of compression. Week 18 removes the domain gap: Whisper tiny.en, base.en and small.en are fine-tuned on CMU Kids itself, and the quantization, magnitude-pruning, Wanda and combined studies are repeated on them. The Week 16 and 17 results are unchanged and remain the zero-shot-transfer experiment; Week 18 is a separate experiment with its own split, its own checkpoints and its own result tag.

**Scope:** 3 CMU-trained checkpoints, 195 compressed-model results (33 quantization-only, 18 magnitude, 18 Wanda, 126 combined) plus 12 FP16 evaluations (untuned Whisper, MyST-trained, CMU-trained, and the CMU-trained models on the unseen-speaker subset). Combined runs apply Wanda at 10%, 20%, 30%, 40%, 45% and 50% sparsity followed by each of seven quantization methods (INT8 naive, FP8 naive, INT4 naive, FP4 naive, BnB INT8, BnB NF4, BnB FP4).

#### Why the Corpus Split Had to Be Rebuilt

The Kaldi recipe that ships with the corpus splits **utterances, not sentences**. Measured with `inspect_cmu_split.py`: 98.4% of the test text also occurs in the training set, and 75 of the 76 test speakers also appear in training. CMU Kids has only about 340 distinct prompts, so a model trained on that split can reach a low test WER by recalling prompt text, which says nothing about generalisation [20]. The archive also contains the CSLU Kids data, which is not used.

`make_cmu_split.py` builds a **sentence-disjoint** split. Utterances that share a prompt code or a normalised transcript are merged into one group (union-find), and whole groups are assigned to test (25%), dev (8%) or train. Ten gender-balanced speakers (five female, five male) are held out entirely: their utterances are removed from train and dev, and their test utterances form the `test_unseen_spk` subset. The script asserts that no transcript, prompt code or utterance id is shared across train, dev and test, and that no held-out speaker appears in train or dev.

| Split | Utterances | Words | Speakers | Distinct sentences |
|---|---|---|---|---|
| Train | 2,893 | 23,373 | 66 | 234 |
| Dev | 359 | 2,424 | 64 | 24 |
| Test | 1,320 | 10,395 | 75 | 96 |
| Test, unseen speakers (subset of test) | 196 | 1,505 | 10 | 59 |

Pool: 5,180 utterances, 41 dropped by the 3-word minimum, 5,139 usable, in 355 groups (largest group 44 utterances, 0.9% of the pool). 567 utterances of the held-out speakers that fall in train or dev groups are unused. Held-out speakers: fadf, fajb, farg, fnjs, fsxe, mcjd, mjmc, mlss, mmbg, msjd. On the test set, one 450-word looping output adds about 4.3 pp to corpus WER; on the unseen-speaker subset it adds about 29.9 pp.

#### Fine-Tuning

Recipe (`26_finetune_whisper_cmu.py`, Hugging Face `Seq2SeqTrainer`, Whisper [10]): effective batch 16, learning rate 1e-5, 100 warm-up steps, seed 42, evaluation four times per epoch, early stopping with patience 8 evaluations. tiny.en and base.en use batch 16; small.en uses batch 4 with 4 gradient-accumulation steps and gradient checkpointing to fit a 7.6 GiB GPU. The recipe was fixed on the dev set alone; the test set was not evaluated until the recipe was final.

The checkpoint is **selected by dev loss, not dev WER**. The dev set contains only 24 distinct sentences, so dev WER moves by whole points when a single utterance loops, while dev loss is smooth. All three models reach their lowest dev loss at epoch 0.75 (about step 135 of 181 per epoch) and overfit afterwards: training stops by early stopping at about epoch 2.76.

| Checkpoint | Zero-shot dev WER | Best dev loss (epoch 0.75) | Dev WER at best loss | Dev loss at stop (epoch 2.76) | Dev WER at stop |
|---|---|---|---|---|---|
| tiny.en (39M) | 30.26% | 0.5910 | 16.56% | 0.7153 | 32.00% |
| base.en (74M) | 20.19% | 0.4945 | 13.63% | 0.5929 | 18.37% |
| small.en (244M) | 13.38% | 0.4806 | 11.89% | 0.5996 | 15.90% |

Models: `kid-whisper-{tiny,base,small}-en-cmu-ours`. Dev WER here is a training-time metric used for early stopping only.

#### Baselines on the Sentence-Disjoint Test Set

All rows use FP16, beam 5, the Whisper English normaliser [10] and the same decoding as every other result in this study. Long outputs are predictions of more than 50 words; the adjusted WER subtracts their estimated contribution (an estimate, not a recomputed WER).

| Model | Training data | Raw WER | Long outputs | Excess (pp) | Adjusted WER |
|---|---|---|---|---|---|
| whisper-tiny.en | none (zero-shot) | 33.49% | 5 | 13.76 | 19.73% |
| Tiny-EN-ours | MyST | 47.99% | 5 | 12.82 | 35.17% |
| **Tiny-EN-CMU** | **CMU train** | 40.17% | 7 | 26.46 | **13.71%** |
| whisper-base.en | none (zero-shot) | 19.99% | 0 | 0.00 | 19.99% |
| Base-EN-ours | MyST | 40.15% | 4 | 13.22 | 26.93% |
| **Base-EN-CMU** | **CMU train** | 40.24% | 7 | 28.64 | **11.60%** |
| whisper-small.en | none (zero-shot) | 21.57% | 2 | 6.92 | 14.65% |
| KID-Whisper Small-EN [1] | MyST | 18.39% | 1 | 2.96 | 15.43% |
| **Small-EN-CMU** | **CMU train** | 24.70% | 4 | 14.16 | **10.54%** |

- **Raw WER misleads in both directions.** Fine-tuning on CMU improves the adjusted WER over the untuned model by 6.02 pp (Tiny), 8.39 pp (Base) and 4.11 pp (Small), yet the raw WER of the fine-tuned models is higher (40.17% vs 33.49%, 40.24% vs 19.99%, 24.70% vs 21.57%) because they produce more looping outputs (7, 7, 4 vs 5, 0, 2). Fine-tuning on 2,893 short utterances makes repetition-loop hallucination [21] more likely; the 7 long outputs of CMU-trained Base account for 28.64 of its 40.24 points.
- **MyST-trained models transfer worse than the untuned models** on adjusted WER for Tiny (35.17% vs 19.73%) and Base (26.93% vs 19.99%), and slightly worse for Small (15.43% vs 14.65%). The MyST fine-tuning does not help on read-aloud child speech with a different recording setup, consistent with the Week 16 finding that CMU is a hard transfer target.

**Unseen speakers** (CMU-trained models, FP16, 196 utterances from 10 held-out speakers): Tiny 24.27% raw (1 long output, adjusted 16.36%), Base 63.79% raw (2 long outputs, adjusted 12.56%), Small 13.06% raw (0 long outputs, adjusted 13.06%). Against the full test set (adjusted 13.71%, 11.60%, 10.54%) the unseen speakers add 2.65, 0.96 and 2.52 pp. The subset is small (59 sentences, one 450-word loop adds 29.9 pp) and was not bootstrapped, so this is a descriptive comparison of adjusted WER only.

#### Cross-Corpus Summary of FP16 Baselines

All rows are FP16 with beam 5 and the Whisper English normaliser [10]. MyST columns are scored on the MyST test set, which is evaluated as concatenated chunks of about 30 s [11]; CMU columns are scored on individual utterances [20]. The official-split column is the Week 16 and 17 test set (the shipped split, 1,599 utterances); the sentence-disjoint columns are the Week 18 test set (1,320 utterances). The two CMU protocols and MyST differ in segmentation and speaking style, so the comparison is descriptive. Adjusted WER is the estimate defined above, with long outputs of more than 50 words removed from the error count [21].

| Size | MyST test: untuned [10] | MyST test: MyST-trained | CMU official split: MyST-trained, raw / adjusted | CMU sentence-disjoint: untuned, raw / adjusted | CMU sentence-disjoint: MyST-trained, raw / adjusted | CMU sentence-disjoint: CMU-trained, raw / adjusted |
|---|---|---|---|---|---|---|
| Tiny (39M) | 19.94% | 14.53% | 37.05% / 36.10% | 33.49% / 19.73% | 47.99% / 35.17% | 40.17% / **13.71%** |
| Base (74M) | 17.20% | 11.91% | 32.12% / 28.23% | 19.99% / 19.99% | 40.15% / 26.93% | 40.24% / **11.60%** |
| Small (244M) | 14.51% | 9.16% [1] | 18.80% / 16.07% | 21.57% / 14.65% | 18.39% / 15.43% | 24.70% / **10.54%** |

The MyST-trained checkpoints are Tiny-EN-ours and Base-EN-ours (Week 7) and the KID-Whisper Small-EN checkpoint [1]; the CMU-trained checkpoints are the Week 18 models.

- **Fine-tuning on MyST gains the same amount at every size on MyST:** 5.41, 5.29 and 5.35 pp over the untuned model (Tiny, Base, Small) [1, 10].
- **That gain does not transfer to CMU Kids.** On the sentence-disjoint test the MyST-trained models are worse than the untuned ones in adjusted WER by 15.44 pp (Tiny, 35.17% vs 19.73%), 6.94 pp (Base, 26.93% vs 19.99%) and 0.78 pp (Small, 15.43% vs 14.65%), so the penalty shrinks as the model grows.
- **Training on CMU Kids removes the penalty.** The CMU-trained models reach adjusted WERs of 13.71%, 11.60% and 10.54%, which is 6.02, 8.39 and 4.11 pp below the untuned models. They sit close to the MyST in-domain figures (14.53%, 11.91%, 9.16%): 0.82 and 0.31 pp lower for Tiny and Base, 1.38 pp higher for Small. This is a descriptive comparison across two corpora and was not tested statistically.
- **Adjusted WER is steadier than raw WER across the two CMU test sets.** For the MyST-trained models the raw WER differs by 10.94, 8.03 and 0.41 pp between the official and sentence-disjoint splits (Tiny, Base, Small), while the adjusted WER differs by 0.93, 1.30 and 0.64 pp. This is consistent with most of the raw difference between the two test sets coming from looping outputs rather than from a change in typical recognition accuracy [21].
- **Raw WER of the CMU-trained models is above the untuned raw WER at all three sizes** (40.17% vs 33.49%, 40.24% vs 19.99%, 24.70% vs 21.57%), because they have 7, 7 and 4 long outputs against 5, 0 and 2. Only the adjusted values show the fine-tuning gain [21].
- **Limits:** the CMU test sets hold 96 distinct sentences, the CMU-trained models have 4 to 7 long outputs each, and the adjusted values are estimates, so differences of about 1 pp (including the MyST versus CMU-trained comparison above) are not established. Bootstrap intervals for the compression results are given below [27, 28].

#### Statistics Used for the Compression Results

Every compression result is compared with the FP16 model of the same size on the same test utterances.

- **Adjusted change** = adjusted WER of the run minus adjusted WER of the FP16 baseline.
- **Interval:** a paired percentile bootstrap (2,000 resamples) [27, 28] in which **whole sentences** are resampled (96 units). The same resamples are used for the run and its baseline. `ns` means the 95% interval contains 0.
- **Why sentences:** the 1,320 test utterances come from only 96 sentences, each read by many children, so resampling single utterances treats correlated readings as independent. For the Tiny baseline the 95% interval of the adjusted WER is 12.63 to 14.83 with utterance resampling, 11.99 to 15.78 with speaker resampling and 11.40 to 16.12 with sentence resampling; sentence resampling is used throughout. Intervals still ignore variation between training runs.
- `*` marks rows with hundreds of long outputs (100 or more), where the loop correction is itself unreliable; read them as breakdown.
- The cell values in the summary tables are the adjusted change in pp with the number of long outputs in parentheses; the baselines have 7 (Tiny), 7 (Base) and 4 (Small).

Scripts: `aggregate_cmu_sd.py`, `bootstrap_cmu_sd.py` (`--cluster sentence`) and `build_cmu_tables.py`. Wanda calibration (256 samples, seed 42 [26]) uses the CMU **train** split, so the calibration data matches the training domain [24]; `22_wanda_pruning_PATCHED.py` and `24_combined_pruning_quantization_PATCHED.py` take `--calib_dir` and refuse to calibrate on the evaluation set.

#### Post-Training Quantization (adjusted change vs FP16, pp; long outputs in parentheses)

| Method | Bits | Tiny | Base | Small |
|---|---|---|---|---|
| INT8 naive | 8 | +0.80 ns (9) | +0.11 ns (10) | -0.07 ns (1) |
| FP8 naive | 8 | -0.15 ns (5) | +0.09 ns (10) | +0.04 ns (4) |
| BnB INT8 | 8 | -0.19 ns (7) | +0.14 ns (9) | -0.03 ns (3) |
| BnB NF4 | 4 | +0.83 (11) | +0.36 ns (4) | +0.19 ns (0) |
| BnB FP4 | 4 | +3.75 (13) | +2.95 (4) | +0.23 ns (2) |
| FP4 naive | 4 | +12.19 (39) | +7.08 (35) | +2.00 (11) |
| INT8 percentile | 8 | +2.31 (43) | +7.34 (39) | +2.48 (21) |
| FP8 percentile | 8 | +2.42 (43) | +5.37 (39) | +2.83 (19) |
| FP4 percentile | 4 | +9.66 (55) | +9.29 (61) | +4.67 (26) |
| INT4 percentile | 4 | +48.00 * (1034) | +13.18 ns * (236) | +7.01 (55) |
| INT4 naive | 4 | +339.52 * (551) | +56.22 * (471) | +21.18 (38) |

- **8-bit is lossless at every size:** all nine 8-bit runs (INT8 naive, FP8 naive, BnB INT8 [13] on three models) have intervals that contain 0.
- **BnB NF4 [14]:** +0.83 pp on Tiny (interval +0.12 to +1.51, measurable), +0.36 on Base (ns) and +0.19 on Small (ns). The cost shrinks with model size. BnB FP4 is measurably worse on Tiny (+3.75) and Base (+2.95, interval +0.42 to +8.22) and not on Small (+0.23, ns).
- **Naive 4-bit and percentile clipping fail.** FP4 naive costs +12.19, +7.08 and +2.00 pp; percentile clipping [17] is measurably worse at every size and for every bit-width except Base INT4 percentile, whose interval is too wide to judge. INT8 percentile costs +2.31, +7.34 and +2.48 pp (raw 170.76%, 142.03% and 77.57%, with 43, 39 and 21 long outputs). INT4 naive produces 551, 471 and 38 long outputs.

#### Magnitude Pruning (adjusted change vs FP16, pp)

| Sparsity | Tiny | Base | Small |
|---|---|---|---|
| 10% | +0.33 (6) | +0.06 ns (8) | +0.16 ns (3) |
| 20% | +0.51 ns (5) | +0.09 ns (10) | -0.18 ns (0) |
| 30% | +1.84 (21) | +0.65 ns (4) | -0.70 (2) |
| 40% | +6.67 ns * (130) | +0.84 ns (47) | +0.06 ns (6) |
| 45% | +78.39 * (407) | +55.84 * (527) | +1.91 (13) |
| 50% | +319.09 * (380) | +59.91 * (1207) | +9.49 (60) |

- **Collapse onset (first sparsity with raw WER above 100%) is 40% for Tiny, 40% for Base and 50% for Small, identical to the MyST-trained Tiny-EN-ours, Base-EN-ours and Small-EN in Week 17** [25].
- **Usable range in adjusted WER:** Tiny is +0.33 at 10% (interval +0.02 to +0.67), unchanged at 20% and measurably worse from 30% (+1.84); Base is unchanged up to 30% (ns) but at 40% already has 47 long outputs against 7 (raw 141.81%), so its adjusted value of +0.84 has an interval of -9.68 to +9.37 and says nothing; Small shows no degradation up to 40% and is measurably worse from 45% (+1.91, interval +0.02 to +4.70). Small at 30% is 0.70 pp better than FP16 (interval -1.42 to -0.03); with 2 long outputs against 4 this is within what loop variation produces, and the result is reported as no degradation, not as an improvement.
- An operating point therefore needs two conditions: adjusted WER near the baseline **and** a long-output count near the baseline.

#### Wanda Pruning (adjusted change vs FP16, pp)

| Sparsity | Tiny | Base | Small |
|---|---|---|---|
| 10% | -0.04 ns (6) | +0.29 ns (9) | +0.05 ns (3) |
| 20% | +0.02 ns (6) | +0.39 (9) | +0.12 ns (2) |
| 30% | +0.77 (5) | +0.72 (9) | +0.22 ns (3) |
| 40% | +3.29 (9) | +1.08 (12) | +0.60 ns (1) |
| 45% | +5.31 (16) | +3.89 (9) | +1.16 ns (4) |
| 50% | +14.39 (37) | +3.77 (8) | +1.55 (1) |

- **No cliff in adjusted WER, and loops stay near baseline.** Base has 8 to 12 long outputs at every level up to 50% and Small has 1 to 4, against 7 and 4 at baseline. Tiny rises from 5 at 30% to 37 at 50% [26].
- **Usable range:** Tiny is unchanged at 10 and 20% and measurably worse from 30% (+0.77, interval +0.22 to +1.32), reaching +14.39 at 50% (raw 134.87%, the only Wanda run above 100%, as for Tiny-EN-ours on MyST). Base is measurably worse from 20% (+0.39, lower bound +0.01), +3.77 at 50%. Small is unchanged up to 45% (+1.16, interval -0.12 to +2.69) and worse at 50% (+1.55).
- **Wanda vs magnitude (adjusted WER):** Wanda is lower in 11 of 18 pairs, including all six at 45% and 50% (by 0.75 to 304.70 pp). The seven pairs where magnitude pruning is lower are Base at 10 to 40% and Small at 20 to 40%, by at most 0.92 pp.
- **Size ordering (Base vs Tiny).** Under magnitude pruning the raw WER of Base is above Tiny at 45% (1494.79% vs 828.56%) and 50% (5043.16% vs 608.70%) but below it at 40% (141.81% vs 375.61%), so the MyST reversal at 40% does not reproduce in the CMU-trained pair; at 45% and 50% it is driven by loop counts (527 and 1,207 long outputs for Base, 407 and 380 for Tiny). In adjusted WER Base is ahead of Tiny at every sparsity under both methods (for Wanda 11.90 to 15.49 vs 13.67 to 28.10, with the 45% and 50% magnitude values unreliable).

#### Combined Wanda Pruning + Quantization (adjusted change vs FP16, pp; long outputs in parentheses)

| Quantization | Sparsity | Tiny | Base | Small |
|---|---|---|---|---|
| INT8 naive | 10% | +0.87 ns (8) | +0.27 ns (10) | +0.03 ns (1) |
| INT8 naive | 20% | -0.12 ns (7) | +0.26 ns (9) | +0.27 ns (2) |
| INT8 naive | 30% | +0.97 (6) | +0.62 (7) | +0.33 ns (1) |
| INT8 naive | 40% | +2.99 (11) | +1.24 (16) | +0.53 ns (1) |
| INT8 naive | 45% | +5.48 (16) | +3.96 (9) | +0.50 ns (3) |
| INT8 naive | 50% | +14.37 (40) | +3.95 (8) | +1.31 (1) |
| FP8 naive | 10% | -0.05 ns (6) | +0.14 ns (11) | +0.05 ns (4) |
| FP8 naive | 20% | +0.07 ns (1) | +0.29 ns (11) | +0.05 ns (1) |
| FP8 naive | 30% | +0.88 (3) | +0.64 (6) | +0.40 ns (1) |
| FP8 naive | 40% | +3.37 (10) | +1.24 (11) | +0.53 ns (3) |
| FP8 naive | 45% | +5.45 (15) | +3.81 (9) | +0.69 ns (3) |
| FP8 naive | 50% | +15.92 (28) | +3.92 (9) | +1.58 (2) |
| BnB INT8 | 10% | -0.24 ns (7) | +0.35 ns (9) | +0.08 ns (5) |
| BnB INT8 | 20% | +0.13 ns (7) | +0.17 ns (9) | +0.04 ns (1) |
| BnB INT8 | 30% | +0.96 (5) | +0.72 (7) | +0.20 ns (2) |
| BnB INT8 | 40% | +4.48 (11) | +1.11 (14) | +0.61 ns (2) |
| BnB INT8 | 45% | +5.46 (17) | +4.00 (10) | +0.99 ns (4) |
| BnB INT8 | 50% | +14.34 (34) | +3.86 (7) | +1.50 (1) |
| BnB NF4 | 10% | +1.01 (12) | +0.38 ns (4) | +0.05 ns (1) |
| BnB NF4 | 20% | +0.94 (9) | +1.28 (6) | +0.21 ns (1) |
| BnB NF4 | 30% | +2.32 (6) | +1.77 (10) | +0.42 ns (1) |
| BnB NF4 | 40% | +6.63 (15) | +1.66 (13) | +0.77 ns (2) |
| BnB NF4 | 45% | +10.01 (19) | +3.06 (14) | +1.15 (4) |
| BnB NF4 | 50% | +16.25 (39) | +5.30 (17) | +1.98 (4) |
| BnB FP4 | 10% | +3.67 (12) | +3.12 (2) | +0.37 ns (2) |
| BnB FP4 | 20% | +4.49 (10) | -3.31 ns (9) | +0.62 ns (3) |
| BnB FP4 | 30% | +5.22 (4) | +2.31 (8) | +0.86 ns (0) |
| BnB FP4 | 40% | +9.16 (19) | -1.80 ns (12) | +0.97 ns (2) |
| BnB FP4 | 45% | +13.52 (33) | +3.91 (12) | +1.36 (1) |
| BnB FP4 | 50% | +23.20 (89) | +5.89 (12) | +2.51 (4) |
| FP4 naive | 10% | +7.59 (44) | +7.02 (34) | +2.07 (11) |
| FP4 naive | 20% | +12.02 (42) | +4.93 (31) | +2.11 (13) |
| FP4 naive | 30% | +9.79 (35) | +5.69 (22) | +2.26 (10) |
| FP4 naive | 40% | +14.09 (42) | +5.53 (36) | +3.49 (6) |
| FP4 naive | 45% | +20.51 (78) | +8.06 (50) | +4.00 (4) |
| FP4 naive | 50% | +53.29 * (196) | +12.95 (38) | +4.91 (8) |
| INT4 naive | 10% | +344.02 * (576) | +51.07 * (463) | +21.24 (37) |
| INT4 naive | 20% | +470.69 * (460) | +50.60 * (426) | +19.74 (33) |
| INT4 naive | 30% | +398.13 * (426) | +52.51 * (429) | +17.93 (24) |
| INT4 naive | 40% | +555.33 * (566) | +37.61 * (456) | +19.48 (23) |
| INT4 naive | 45% | +187.80 * (645) | +18.57 ns * (516) | +20.62 (20) |
| INT4 naive | 50% | +853.43 * (552) | +36.69 * (495) | +21.02 (47) |

Cost of the quantization step on top of Wanda alone (adjusted WER of combined minus Wanda alone at the same sparsity, in pp, at 10% / 20% / 30% / 40% / 45% / 50%):

| Quantization | Tiny | Base | Small |
|---|---|---|---|
| INT8 naive | +0.91 / -0.13 / +0.20 / -0.30 / +0.18 / -0.02 | -0.03 / -0.13 / -0.09 / +0.17 / +0.07 / +0.18 | -0.03 / +0.16 / +0.11 / -0.07 / -0.66 / -0.24 |
| FP8 naive | -0.01 / +0.05 / +0.11 / +0.08 / +0.14 / +1.53 | -0.15 / -0.11 / -0.08 / +0.16 / -0.08 / +0.14 | 0.00 / -0.07 / +0.17 / -0.07 / -0.47 / +0.02 |
| BnB INT8 | -0.20 / +0.11 / +0.19 / +1.19 / +0.15 / -0.05 | +0.06 / -0.23 / 0.00 / +0.02 / +0.11 / +0.09 | +0.02 / -0.09 / -0.02 / +0.01 / -0.17 / -0.05 |
| BnB NF4 | +1.05 / +0.92 / +1.55 / +3.34 / +4.70 / +1.86 | +0.08 / +0.88 / +1.05 / +0.58 / -0.82 / +1.53 | 0.00 / +0.09 / +0.20 / +0.18 / -0.01 / +0.42 |
| BnB FP4 | +3.71 / +4.47 / +4.45 / +5.87 / +8.21 / +8.81 | +2.82 / -3.71 / +1.60 / -2.89 / +0.02 / +2.12 | +0.31 / +0.50 / +0.64 / +0.38 / +0.19 / +0.95 |
| FP4 naive | +7.62 / +12.00 / +9.02 / +10.80 / +15.20 / +38.90 | +6.73 / +4.53 / +4.97 / +4.45 / +4.18 / +9.18 | +2.02 / +1.99 / +2.04 / +2.89 / +2.83 / +3.36 |
| INT4 naive | +344.05 / +470.67 / +397.35 / +552.04 / +182.49 / +839.04 | +50.78 / +50.20 / +51.79 / +36.54 / +14.68 / +32.92 | +21.18 / +19.62 / +17.70 / +18.88 / +19.45 / +19.47 |

- **8-bit stacks on Wanda at no cost.** INT8 naive, FP8 naive and BnB INT8 [13] change the adjusted WER of Wanda alone by at most 0.31 pp in 49 of the 54 comparisons [26]. The five exceptions are Tiny INT8 naive at 10% (+0.91, interval against FP16 contains 0), Tiny FP8 at 50% (+1.53), Tiny BnB INT8 at 40% (+1.19), and Small INT8 naive and FP8 at 45% (-0.66 and -0.47, where the combined run is below Wanda alone, which is loop variation and not a gain).
- **4-bit cost depends on the quantizer and the size.** BnB NF4 [14] adds +0.92 to +4.70 pp on Tiny, -0.82 to +1.53 on Base and -0.01 to +0.42 on Small; BnB FP4 adds +3.71 to +8.81 on Tiny, +0.02 to +2.82 on Base (excluding the two artifacts below) and +0.19 to +0.95 on Small. FP4 naive adds +7.62 to +38.90 on Tiny, +4.18 to +9.18 on Base and +1.99 to +3.36 on Small at every sparsity, including 10%, so its cost comes from the quantizer and not from the pruning.
- **INT4 naive fails with Wanda at every sparsity.** It adds +182.49 to +839.04 pp on Tiny (hundreds of long outputs, so the adjusted value is unreliable at every sparsity), +14.68 to +51.79 on Base (also unreliable; the 45% run has an interval from -43.74 to +58.64) and +17.70 to +21.18 on Small, where the adjusted value is reliable and every interval excludes 0 (+17.93 to +21.24 against FP16). The cost is already present at 10% sparsity, so it comes from the quantizer [14]. The Week 19 group-wise runs show on MyST that most of the per-channel INT4 failure is a scale-granularity effect; group-wise INT4 was not run on CMU.
- **Against FP16, the number of combined runs with an interval that excludes 0 is 36 of 42 on Tiny, 32 of 42 on Base and 19 of 42 on Small.** The 8-bit runs (INT8 naive, FP8 naive, BnB INT8) have intervals containing 0 up to 20% on Tiny and Base (twelve of 36 runs on the two models) and up to 45% on Small (all fifteen 8-bit runs from 10% to 45%, upper bound at most +2.41, BnB INT8 at 45%). On Small, BnB NF4 and BnB FP4 have intervals containing 0 up to 40% sparsity (upper bounds from +0.52 for NF4 at 10% to +2.20 for BnB FP4 at 40%) and are measurable at 45% (+1.15 and +1.36) and 50% (+1.98 and +2.51). No 4-bit combination on Tiny has an interval containing 0 (the smallest change is +0.94, NF4 at 20%); on Base only BnB NF4 at 10% (+0.38) does, apart from the artifacts and INT4 naive at 45% (interval -43.74 to +58.64, adjusted value unreliable).
- **Base BnB FP4 + Wanda at 20% and 40% are artifacts of the correction, not gains.** Their adjusted WER of 8.29% and 9.80% is below the FP16 value of 11.60%, but the intervals run from -13.35 to +1.49 and from -12.36 to +3.26 (widths of 14.8 and 15.6 pp), they have 9 and 12 long outputs against 7, and their raw WER is 39.50% and 45.38%. The neighbouring runs at 10% and 30% cost +3.12 and +2.31 pp. Both are excluded from the operating points.

#### Operating Points

Two criteria, both requiring a reliable adjusted estimate (not `*`), at most twice the baseline's long outputs, and an interval no wider than 5 pp: (a) the most compressed configuration (smallest theoretical size) with an adjusted change of at most +2 pp, the convention used for MyST in Week 15; (b) the most compressed configuration whose interval contains 0. Theoretical size assumes every weight at its stated bit-width plus a 1-bit-per-weight mask for pruned layers; stored size is the checkpoint that was actually evaluated.

| Checkpoint | Criterion | Configuration | Adjusted WER | Change vs FP16 [95% CI] | Long outputs | Theoretical size (MB) | Reduction | Stored size (MB) |
|---|---|---|---|---|---|---|---|---|
| Tiny-EN-CMU | within +2 pp | BnB NF4 | 14.54% | +0.83 [+0.12, +1.51] | 11 | 18.0 | 75.0% | 48.4 |
| Tiny-EN-CMU | no measurable loss | INT8 naive + Wanda 0.20 | 13.59% | -0.12 [-0.52, +0.30] ns | 7 | 34.7 | 51.8% | 75.4 |
| Base-EN-CMU | within +2 pp | BnB NF4 + Wanda 0.40 | 13.26% | +1.66 [+0.56, +2.69] | 13 | 32.5 | 76.5% | 75.5 |
| Base-EN-CMU | no measurable loss | BnB NF4 | 11.96% | +0.36 [-0.12, +0.86] ns | 4 | 34.6 | 75.0% | 75.5 |
| Small-EN-CMU | within +2 pp | BnB NF4 + Wanda 0.50 | 12.52% | +1.98 [+0.89, +3.10] | 4 | 92.2 | 80.0% | 177.6 |
| Small-EN-CMU | no measurable loss | BnB NF4 + Wanda 0.40 | 11.31% | +0.77 [-0.18, +1.81] ns | 2 | 103.6 | 77.5% | 177.6 |

For Tiny, FP8 naive + Wanda 0.20 (+0.07 [-0.31, +0.48] ns, 1 long output) has the same theoretical size and also qualifies, as does BnB INT8 + Wanda 0.20 (+0.13 [-0.26, +0.59] ns, 7 long outputs, 34.7 MB theoretical and 56.3 MB stored), and BnB INT8 (36.0 MB, 50.0%, -0.19 ns) is the smallest stored checkpoint among the no-measurable-loss runs (56.3 MB against 75.4 MB for the simulated 8-bit runs). For Small, BnB FP4 + Wanda 0.40 (+0.97 [-0.06, +2.20] ns) ties with NF4 at 103.6 MB; the 8-bit runs stay within an interval containing 0 up to Wanda 45% (160.5 MB, 65.2% smaller, +0.50 for INT8, +0.69 for FP8 and +0.99 for BnB INT8, whose stored size is 272.1 MB). Base reaches 76.5% with Wanda 40% + NF4 for +1.66 pp, only 1.5 percentage points of reduction more than NF4 alone (75.0%, +0.36 pp). Pruning without quantization stays below 45% theoretical reduction: within +2 pp it reaches Wanda 30% on Tiny (55.5 MB, 22.9% smaller, +0.77), Wanda 40% on Base (93.2 MB, 32.7% smaller, +1.08) and Wanda 50% on Small (262.4 MB, 43.1% smaller, +1.55); Small at Wanda 45% (285.4 MB, 38.1% smaller, +1.16) is the only one of these whose interval contains 0.

**Storage caveats.**
- **A bitmask is expensive next to 4-bit weights.** A 1-bit mask adds 25% to a 4-bit weight, so pruning combined with 4-bit reduces size by a meaningful amount only from 40% sparsity [23]: at 10% and 20% the combined size is larger than NF4 alone (22.5 and 20.8 MB on Tiny, 42.5 and 39.1 MB on Base, 137.6 and 126.3 MB on Small, against 18.0, 34.6 and 115.3 MB); at 30% it is 19.0, 35.8 and 115.0 MB; at 40% it is 17.3, 32.5 and 103.6 MB; at 45% and 50% it is 16.5 and 15.6 MB (Tiny), 30.7 and 29.1 MB (Base), 98.0 and 92.2 MB (Small).
- **Stored size is far above theoretical size for BnB.** The stored BnB NF4 checkpoints are 48.4, 75.5 and 177.6 MB against 18.0, 34.6 and 115.3 MB theoretical, i.e. 32.8%, 45.5% and 61.5% smaller than FP16 rather than 75.0%. This is consistent with the token embedding (about 19.9M parameters, 38.0 MB in FP16 for Tiny) staying in FP16 and with zeros being stored densely. Naive and percentile quantization are simulated, so their stored size equals the FP16 size.

#### Week 18 Key Findings

1. **The shipped Kaldi split leaks:** 98.4% of the test text occurs in training and 75 of 76 test speakers appear in training [20]. A sentence-disjoint split (96 test sentences, 59 of them from 10 unseen speakers) is needed before a CMU-trained model can be evaluated.
2. **Fine-tuning on CMU helps the adjusted WER by 4.1 to 8.4 pp over the untuned model, but raises raw WER**, because 2,893 short training utterances make looping outputs more likely (Base: 0 to 7 long outputs) [21]. The MyST-trained checkpoints transfer worse than the untuned ones.
3. **The best dev loss occurs at epoch 0.75 for all three sizes** and every model overfits afterwards (dev WER of tiny.en 16.56% at the best loss, 32.00% at stop).
4. **8-bit quantization is lossless at every size** (nine of nine intervals contain 0); **BnB NF4 costs 0.83, 0.36 and 0.19 pp** on Tiny, Base and Small; **BnB FP4 is measurable on Tiny and Base only**; naive 4-bit and percentile clipping fail at every size [13, 14, 17].
5. **Magnitude-pruning collapse onset is identical to MyST** (Tiny 40%, Base 40%, Small 50%) [25], and an operating point needs both a near-baseline adjusted WER and a near-baseline long-output count (Base at 40% fails the second).
6. **Wanda has no cliff** and keeps loops near baseline; it beats magnitude pruning wherever magnitude pruning collapses (all six pairs at 45% and 50%) and is not better at light sparsity on Base and Small [26].
7. **The MyST size reversal at 40% does not reproduce** in the CMU-trained pair; raw reversals at 45% and 50% reflect Base's loop counts, and Base is ahead of Tiny in adjusted WER at every level under both methods.
8. **Combined compression (Wanda at 10 to 50% with seven quantizers, 126 runs):** 8-bit (INT8 naive, FP8 naive, BnB INT8) adds at most 0.31 pp to Wanda alone in 49 of 54 comparisons [26]; naive INT4 fails at every sparsity (+182.49 to +839.04 pp on Tiny, +14.68 to +51.79 on Base, +17.70 to +21.18 on Small) [14]; the NF4 cost shrinks with size (Tiny +0.92 to +4.70, Base -0.82 to +1.53, Small -0.01 to +0.42 pp) [14]; Small tolerates 8-bit + Wanda up to 45% (160.5 MB, 65.2% smaller theoretically) and NF4 or BnB FP4 + Wanda 40% with intervals containing 0 (103.6 MB, 77.5%), and reaches 80.0% within +2 pp (NF4 + Wanda 50%, 92.2 MB). Tiny has no 4-bit combination with an interval containing 0; its no-measurable-loss point is 8-bit + Wanda 20% (34.7 MB, 51.8%). Two Base BnB FP4 runs (Wanda 20% and 40%) fall below the FP16 value only through the loop correction and are excluded.
9. **Theoretical size overstates the saving for small models:** the BnB NF4 checkpoint of Tiny is 32.8% smaller than FP16, not 75.0%, and a bitmask only pays off meaningfully next to 4-bit weights from 40% sparsity [23]; at 10% and 20% the combined 4-bit checkpoint is larger than NF4 alone.
10. **Methodological:** the 1,320 test utterances are only 96 sentences, so utterance-level bootstrap intervals are too narrow; sentence resampling widens the Tiny baseline interval from 12.63-14.83 to 11.40-16.12 [27, 28]. Conclusions about differences below about 1 pp are limited to "measurable on this test set".
11. **Cross-corpus summary:** fine-tuning on MyST gains 5.3 to 5.4 pp on MyST at every size but leaves the models worse than untuned on CMU Kids (adjusted +15.44, +6.94 and +0.78 pp for Tiny, Base and Small); training on CMU Kids gives adjusted WERs of 13.71%, 11.60% and 10.54%, close to the MyST in-domain 14.53%, 11.91% and 9.16% [1, 10, 20].

#### Full Week 18 Results

`ns` = interval contains 0; `*` = hundreds of long outputs, adjusted value unreliable. Sizes in MB.

##### Tiny-EN-CMU: FP16 baseline 40.17% raw, 13.71% adjusted, 7 long outputs, 72.0 MB

**Post-training quantization**

| Method | WER (%) | Adjusted WER (%) | Adjusted change vs FP16 [95% CI] | Long outputs | Theoretical size (MB) | Stored size (MB) |
|---|---|---|---|---|---|---|
| INT8 naive | 48.57% | 14.51% | +0.80 [-0.15, +2.46] ns | 9 | 36.0 | 75.4 |
| FP8 naive | 34.69% | 13.56% | -0.15 [-0.57, +0.21] ns | 5 | 36.0 | 75.4 |
| BnB INT8 | 43.05% | 13.52% | -0.19 [-0.39, +0.00] ns | 7 | 36.0 | 56.3 |
| BnB NF4 | 47.94% | 14.54% | +0.83 [+0.12, +1.51] | 11 | 18.0 | 48.4 |
| BnB FP4 | 63.90% | 17.45% | +3.75 [+2.60, +5.08] | 13 | 18.0 | 48.4 |
| FP4 naive | 175.98% | 25.90% | +12.19 [+6.20, +20.03] | 39 | 18.0 | 75.4 |
| INT8 percentile | 170.76% | 16.01% | +2.31 [+1.40, +3.29] | 43 | 36.0 | 75.4 |
| FP8 percentile | 175.00% | 16.14% | +2.42 [+1.45, +3.48] | 43 | 36.0 | 75.4 |
| FP4 percentile | 198.67% | 23.37% | +9.66 [+7.30, +12.31] | 55 | 18.0 | 75.4 |
| INT4 percentile | 4081.82% | 61.71% | +48.00 [+21.59, +70.41] * | 1034 | 18.0 | 75.4 |
| INT4 naive | 2497.39% | 353.23% | +339.52 [+255.64, +427.10] * | 551 | 18.0 | 75.4 |

**Magnitude pruning (per layer)**

| Method | WER (%) | Adjusted WER (%) | Adjusted change vs FP16 [95% CI] | Long outputs | Theoretical size (MB) | Stored size (MB) |
|---|---|---|---|---|---|---|
| Magnitude 0.10 | 32.97% | 14.04% | +0.33 [+0.02, +0.67] | 6 | 69.4 | 72.0 |
| Magnitude 0.20 | 28.96% | 14.22% | +0.51 [-0.06, +1.15] ns | 5 | 62.5 | 72.0 |
| Magnitude 0.30 | 82.67% | 15.55% | +1.84 [+0.92, +2.80] | 21 | 55.5 | 72.0 |
| Magnitude 0.40 | 375.61% | 20.38% | +6.67 [-7.04, +16.79] ns * | 130 | 48.6 | 72.0 |
| Magnitude 0.45 | 828.56% | 92.10% | +78.39 [+60.06, +99.90] * | 407 | 45.1 | 72.0 |
| Magnitude 0.50 | 608.70% | 332.80% | +319.09 [+276.67, +368.49] * | 380 | 41.6 | 72.0 |

**Wanda pruning**

| Method | WER (%) | Adjusted WER (%) | Adjusted change vs FP16 [95% CI] | Long outputs | Theoretical size (MB) | Stored size (MB) |
|---|---|---|---|---|---|---|
| Wanda 0.10 | 36.06% | 13.67% | -0.04 [-0.23, +0.16] ns | 6 | 69.5 | 72.0 |
| Wanda 0.20 | 32.70% | 13.73% | +0.02 [-0.38, +0.43] ns | 6 | 62.6 | 72.0 |
| Wanda 0.30 | 31.56% | 14.48% | +0.77 [+0.22, +1.32] | 5 | 55.5 | 72.0 |
| Wanda 0.40 | 44.13% | 17.00% | +3.29 [+1.84, +5.01] | 9 | 48.7 | 72.0 |
| Wanda 0.45 | 67.83% | 19.02% | +5.31 [+3.41, +7.33] | 16 | 45.2 | 72.0 |
| Wanda 0.50 | 134.87% | 28.10% | +14.39 [+9.53, +20.56] | 37 | 41.6 | 72.0 |

**Wanda pruning followed by quantization**

| Method | WER (%) | Adjusted WER (%) | Adjusted change vs FP16 [95% CI] | Long outputs | Theoretical size (MB) | Stored size (MB) |
|---|---|---|---|---|---|---|
| INT8 naive + Wanda 0.10 | 38.92% | 14.58% | +0.87 [-0.08, +2.57] ns | 8 | 38.2 | 75.4 |
| FP8 naive + Wanda 0.10 | 36.04% | 13.66% | -0.05 [-0.39, +0.27] ns | 6 | 38.2 | 75.4 |
| INT4 naive + Wanda 0.10 | 2535.93% | 357.73% | +344.02 [+258.90, +439.67] * | 576 | 22.5 | 75.4 |
| FP4 naive + Wanda 0.10 | 195.66% | 21.30% | +7.59 [+4.80, +10.83] | 44 | 22.5 | 75.4 |
| BnB INT8 + Wanda 0.10 | 40.13% | 13.47% | -0.24 [-0.48, +0.01] ns | 7 | 38.2 | 56.3 |
| BnB NF4 + Wanda 0.10 | 53.89% | 14.73% | +1.01 [+0.30, +1.85] | 12 | 22.5 | 48.4 |
| BnB FP4 + Wanda 0.10 | 59.33% | 17.39% | +3.67 [+2.55, +4.92] | 12 | 22.5 | 48.4 |
| INT8 naive + Wanda 0.20 | 36.49% | 13.59% | -0.12 [-0.52, +0.30] ns | 7 | 34.7 | 75.4 |
| FP8 naive + Wanda 0.20 | 18.01% | 13.78% | +0.07 [-0.31, +0.48] ns | 1 | 34.7 | 75.4 |
| INT4 naive + Wanda 0.20 | 2114.96% | 484.40% | +470.69 [+366.50, +578.84] * | 460 | 20.8 | 75.4 |
| FP4 naive + Wanda 0.20 | 191.18% | 25.73% | +12.02 [+6.40, +19.55] | 42 | 20.8 | 75.4 |
| BnB INT8 + Wanda 0.20 | 35.37% | 13.84% | +0.13 [-0.26, +0.59] ns | 7 | 34.7 | 56.3 |
| BnB NF4 + Wanda 0.20 | 40.04% | 14.65% | +0.94 [+0.34, +1.52] | 9 | 20.8 | 48.4 |
| BnB FP4 + Wanda 0.20 | 48.29% | 18.20% | +4.49 [+2.91, +6.58] | 10 | 20.8 | 48.4 |
| INT8 naive + Wanda 0.30 | 37.48% | 14.68% | +0.97 [+0.40, +1.60] | 6 | 31.2 | 75.4 |
| FP8 naive + Wanda 0.30 | 24.49% | 14.59% | +0.88 [+0.29, +1.48] | 3 | 31.2 | 75.4 |
| INT4 naive + Wanda 0.30 | 1955.34% | 411.84% | +398.13 [+296.92, +502.35] * | 426 | 19.0 | 75.4 |
| FP4 naive + Wanda 0.30 | 152.16% | 23.50% | +9.79 [+5.78, +16.44] | 35 | 19.0 | 75.4 |
| BnB INT8 + Wanda 0.30 | 35.85% | 14.68% | +0.96 [+0.41, +1.51] | 5 | 31.2 | 56.3 |
| BnB NF4 + Wanda 0.30 | 31.22% | 16.03% | +2.32 [+1.40, +3.27] | 6 | 19.0 | 48.4 |
| BnB FP4 + Wanda 0.30 | 35.14% | 18.93% | +5.22 [+3.98, +6.58] | 4 | 19.0 | 48.4 |
| INT8 naive + Wanda 0.40 | 50.37% | 16.70% | +2.99 [+1.76, +4.37] | 11 | 27.8 | 75.4 |
| FP8 naive + Wanda 0.40 | 49.66% | 17.08% | +3.37 [+2.01, +4.97] | 10 | 27.8 | 75.4 |
| INT4 naive + Wanda 0.40 | 2256.39% | 569.04% | +555.33 [+433.16, +687.64] * | 566 | 17.3 | 75.4 |
| FP4 naive + Wanda 0.40 | 184.00% | 27.80% | +14.09 [+10.57, +18.48] | 42 | 17.3 | 75.4 |
| BnB INT8 + Wanda 0.40 | 52.17% | 18.19% | +4.48 [+2.56, +7.12] | 11 | 27.8 | 56.3 |
| BnB NF4 + Wanda 0.40 | 62.10% | 20.34% | +6.63 [+4.72, +8.85] | 15 | 17.3 | 48.4 |
| BnB FP4 + Wanda 0.40 | 86.03% | 22.87% | +9.16 [+6.70, +11.87] | 19 | 17.3 | 48.4 |
| INT8 naive + Wanda 0.45 | 69.42% | 19.19% | +5.48 [+3.57, +7.60] | 16 | 26.0 | 75.4 |
| FP8 naive + Wanda 0.45 | 57.70% | 19.16% | +5.45 [+3.53, +7.54] | 15 | 26.0 | 75.4 |
| INT4 naive + Wanda 0.45 | 2140.49% | 201.51% | +187.80 [+146.62, +231.98] * | 645 | 16.5 | 75.4 |
| FP4 naive + Wanda 0.45 | 362.07% | 34.22% | +20.51 [+14.70, +27.35] | 78 | 16.5 | 75.4 |
| BnB INT8 + Wanda 0.45 | 65.58% | 19.16% | +5.46 [+3.59, +7.60] | 17 | 26.0 | 56.3 |
| BnB NF4 + Wanda 0.45 | 86.25% | 23.72% | +10.01 [+6.22, +16.37] | 19 | 16.5 | 48.4 |
| BnB FP4 + Wanda 0.45 | 142.48% | 27.23% | +13.52 [+10.42, +16.84] | 33 | 16.5 | 48.4 |
| INT8 naive + Wanda 0.50 | 144.67% | 28.08% | +14.37 [+9.59, +20.52] | 40 | 24.3 | 75.4 |
| FP8 naive + Wanda 0.50 | 103.45% | 29.63% | +15.92 [+9.39, +25.59] | 28 | 24.3 | 75.4 |
| INT4 naive + Wanda 0.50 | 2585.62% | 867.14% | +853.43 [+685.89, +1054.92] * | 552 | 15.6 | 75.4 |
| FP4 naive + Wanda 0.50 | 843.33% | 67.00% | +53.29 [+36.23, +73.09] * | 196 | 15.6 | 75.4 |
| BnB INT8 + Wanda 0.50 | 134.40% | 28.05% | +14.34 [+9.51, +20.42] | 34 | 24.3 | 56.3 |
| BnB NF4 + Wanda 0.50 | 137.02% | 29.96% | +16.25 [+12.81, +20.04] | 39 | 15.6 | 48.4 |
| BnB FP4 + Wanda 0.50 | 273.06% | 36.91% | +23.20 [+18.67, +28.18] | 89 | 15.6 | 48.4 |

##### Base-EN-CMU: FP16 baseline 40.24% raw, 11.60% adjusted, 7 long outputs, 138.5 MB

**Post-training quantization**

| Method | WER (%) | Adjusted WER (%) | Adjusted change vs FP16 [95% CI] | Long outputs | Theoretical size (MB) | Stored size (MB) |
|---|---|---|---|---|---|---|
| INT8 naive | 51.04% | 11.71% | +0.11 [-0.22, +0.45] ns | 10 | 69.2 | 122.0 |
| FP8 naive | 49.47% | 11.69% | +0.09 [-0.15, +0.45] ns | 10 | 69.2 | 122.0 |
| BnB INT8 | 43.76% | 11.74% | +0.14 [-0.11, +0.49] ns | 9 | 69.2 | 96.5 |
| BnB NF4 | 27.14% | 11.96% | +0.36 [-0.12, +0.86] ns | 4 | 34.6 | 75.5 |
| BnB FP4 | 28.84% | 14.55% | +2.95 [+0.42, +8.22] | 4 | 34.6 | 75.5 |
| FP4 naive | 163.12% | 18.69% | +7.08 [+3.44, +12.89] | 35 | 34.6 | 122.0 |
| INT8 percentile | 142.03% | 18.94% | +7.34 [+4.21, +12.55] | 39 | 69.2 | 122.0 |
| FP8 percentile | 132.46% | 16.97% | +5.37 [+3.67, +7.43] | 39 | 69.2 | 122.0 |
| FP4 percentile | 206.75% | 20.90% | +9.29 [+7.22, +11.61] | 61 | 34.6 | 122.0 |
| INT4 percentile | 738.03% | 24.78% | +13.18 [-2.00, +24.48] ns * | 236 | 34.6 | 122.0 |
| INT4 naive | 1737.18% | 67.82% | +56.22 [+40.05, +75.06] * | 471 | 34.6 | 122.0 |

**Magnitude pruning (per layer)**

| Method | WER (%) | Adjusted WER (%) | Adjusted change vs FP16 [95% CI] | Long outputs | Theoretical size (MB) | Stored size (MB) |
|---|---|---|---|---|---|---|
| Magnitude 0.10 | 43.95% | 11.67% | +0.06 [-0.11, +0.23] ns | 8 | 133.4 | 138.5 |
| Magnitude 0.20 | 51.65% | 11.69% | +0.09 [-0.49, +0.62] ns | 10 | 119.9 | 138.5 |
| Magnitude 0.30 | 29.20% | 12.26% | +0.65 [-0.18, +1.33] ns | 4 | 106.5 | 138.5 |
| Magnitude 0.40 | 141.81% | 12.45% | +0.84 [-9.68, +9.37] ns | 47 | 93.0 | 138.5 |
| Magnitude 0.45 | 1494.79% | 67.44% | +55.84 [+10.47, +127.00] * | 527 | 86.3 | 138.5 |
| Magnitude 0.50 | 5043.16% | 71.51% | +59.91 [+32.10, +82.15] * | 1207 | 79.5 | 138.5 |

**Wanda pruning**

| Method | WER (%) | Adjusted WER (%) | Adjusted change vs FP16 [95% CI] | Long outputs | Theoretical size (MB) | Stored size (MB) |
|---|---|---|---|---|---|---|
| Wanda 0.10 | 49.03% | 11.90% | +0.29 [-0.10, +0.80] ns | 9 | 133.4 | 138.5 |
| Wanda 0.20 | 44.41% | 12.00% | +0.39 [+0.01, +0.85] | 9 | 120.0 | 138.5 |
| Wanda 0.30 | 43.25% | 12.32% | +0.72 [+0.16, +1.39] | 9 | 106.6 | 138.5 |
| Wanda 0.40 | 53.25% | 12.68% | +1.08 [+0.05, +2.12] | 12 | 93.2 | 138.5 |
| Wanda 0.45 | 44.12% | 15.49% | +3.89 [+1.85, +7.15] | 9 | 86.4 | 138.5 |
| Wanda 0.50 | 40.63% | 15.38% | +3.77 [+2.46, +5.09] | 8 | 79.5 | 138.5 |

**Wanda pruning followed by quantization**

| Method | WER (%) | Adjusted WER (%) | Adjusted change vs FP16 [95% CI] | Long outputs | Theoretical size (MB) | Stored size (MB) |
|---|---|---|---|---|---|---|
| INT8 naive + Wanda 0.10 | 50.38% | 11.87% | +0.27 [-0.10, +0.74] ns | 10 | 72.8 | 122.0 |
| FP8 naive + Wanda 0.10 | 58.40% | 11.74% | +0.14 [-0.19, +0.52] ns | 11 | 72.8 | 122.0 |
| INT4 naive + Wanda 0.10 | 1599.95% | 62.67% | +51.07 [+37.13, +66.65] * | 463 | 42.5 | 122.0 |
| FP4 naive + Wanda 0.10 | 158.94% | 18.62% | +7.02 [+3.38, +12.68] | 34 | 42.5 | 122.0 |
| BnB INT8 + Wanda 0.10 | 46.76% | 11.95% | +0.35 [-0.01, +0.80] ns | 9 | 72.8 | 96.5 |
| BnB NF4 + Wanda 0.10 | 28.83% | 11.98% | +0.38 [-0.02, +0.81] ns | 4 | 42.5 | 75.5 |
| BnB FP4 + Wanda 0.10 | 21.79% | 14.72% | +3.12 [+0.53, +8.43] | 2 | 42.5 | 75.5 |
| INT8 naive + Wanda 0.20 | 44.17% | 11.87% | +0.26 [-0.23, +0.79] ns | 9 | 66.0 | 122.0 |
| FP8 naive + Wanda 0.20 | 58.48% | 11.89% | +0.29 [-0.17, +0.85] ns | 11 | 66.0 | 122.0 |
| INT4 naive + Wanda 0.20 | 1511.33% | 62.20% | +50.60 [+37.00, +65.98] * | 426 | 39.1 | 122.0 |
| FP4 naive + Wanda 0.20 | 144.22% | 16.53% | +4.93 [+3.29, +7.08] | 31 | 39.1 | 122.0 |
| BnB INT8 + Wanda 0.20 | 44.23% | 11.77% | +0.17 [-0.24, +0.63] ns | 9 | 66.0 | 96.5 |
| BnB NF4 + Wanda 0.20 | 37.14% | 12.88% | +1.28 [+0.18, +3.00] | 6 | 39.1 | 75.5 |
| BnB FP4 + Wanda 0.20 | 39.50% | 8.29% | -3.31 [-13.35, +1.49] ns | 9 | 39.1 | 75.5 |
| INT8 naive + Wanda 0.30 | 36.76% | 12.23% | +0.62 [+0.10, +1.23] | 7 | 59.4 | 122.0 |
| FP8 naive + Wanda 0.30 | 34.63% | 12.24% | +0.64 [+0.02, +1.32] | 6 | 59.4 | 122.0 |
| INT4 naive + Wanda 0.30 | 1440.07% | 64.11% | +52.51 [+39.07, +68.80] * | 429 | 35.8 | 122.0 |
| FP4 naive + Wanda 0.30 | 99.99% | 17.30% | +5.69 [+3.66, +8.37] | 22 | 35.8 | 122.0 |
| BnB INT8 + Wanda 0.30 | 33.87% | 12.32% | +0.72 [+0.16, +1.38] | 7 | 59.4 | 96.5 |
| BnB NF4 + Wanda 0.30 | 51.17% | 13.37% | +1.77 [+0.50, +3.48] | 10 | 35.8 | 75.5 |
| BnB FP4 + Wanda 0.30 | 39.22% | 13.92% | +2.31 [+0.79, +4.78] | 8 | 35.8 | 75.5 |
| INT8 naive + Wanda 0.40 | 68.60% | 12.85% | +1.24 [+0.20, +2.34] | 16 | 52.7 | 122.0 |
| FP8 naive + Wanda 0.40 | 51.88% | 12.84% | +1.24 [+0.22, +2.24] | 11 | 52.7 | 122.0 |
| INT4 naive + Wanda 0.40 | 1384.88% | 49.22% | +37.61 [+10.92, +59.24] * | 456 | 32.5 | 122.0 |
| FP4 naive + Wanda 0.40 | 138.14% | 17.13% | +5.53 [+3.45, +7.82] | 36 | 32.5 | 122.0 |
| BnB INT8 + Wanda 0.40 | 62.70% | 12.70% | +1.11 [+0.11, +2.08] | 14 | 52.7 | 96.5 |
| BnB NF4 + Wanda 0.40 | 58.40% | 13.26% | +1.66 [+0.56, +2.69] | 13 | 32.5 | 75.5 |
| BnB FP4 + Wanda 0.40 | 45.38% | 9.80% | -1.80 [-12.36, +3.26] ns | 12 | 32.5 | 75.5 |
| INT8 naive + Wanda 0.45 | 45.19% | 15.56% | +3.96 [+1.95, +7.24] | 9 | 49.3 | 122.0 |
| FP8 naive + Wanda 0.45 | 44.94% | 15.41% | +3.81 [+1.70, +7.05] | 9 | 49.3 | 122.0 |
| INT4 naive + Wanda 0.45 | 1595.31% | 30.17% | +18.57 [-43.74, +58.64] ns * | 516 | 30.7 | 122.0 |
| FP4 naive + Wanda 0.45 | 188.00% | 19.67% | +8.06 [+5.49, +11.08] | 50 | 30.7 | 122.0 |
| BnB INT8 + Wanda 0.45 | 52.37% | 15.60% | +4.00 [+1.94, +7.29] | 10 | 49.3 | 96.5 |
| BnB NF4 + Wanda 0.45 | 56.93% | 14.67% | +3.06 [+1.88, +4.21] | 14 | 30.7 | 75.5 |
| BnB FP4 + Wanda 0.45 | 46.59% | 15.51% | +3.91 [+2.73, +5.15] | 12 | 30.7 | 75.5 |
| INT8 naive + Wanda 0.50 | 40.37% | 15.56% | +3.95 [+2.65, +5.29] | 8 | 45.9 | 122.0 |
| FP8 naive + Wanda 0.50 | 42.62% | 15.52% | +3.92 [+2.55, +5.32] | 9 | 45.9 | 122.0 |
| INT4 naive + Wanda 0.50 | 1690.39% | 48.29% | +36.69 [+21.76, +49.64] * | 495 | 29.1 | 122.0 |
| FP4 naive + Wanda 0.50 | 138.95% | 24.56% | +12.95 [+9.09, +17.80] | 38 | 29.1 | 122.0 |
| BnB INT8 + Wanda 0.50 | 37.08% | 15.46% | +3.86 [+2.53, +5.19] | 7 | 45.9 | 96.5 |
| BnB NF4 + Wanda 0.50 | 64.98% | 16.91% | +5.30 [+3.76, +6.97] | 17 | 29.1 | 75.5 |
| BnB FP4 + Wanda 0.50 | 41.12% | 17.49% | +5.89 [+4.08, +7.75] | 12 | 29.1 | 75.5 |

##### Small-EN-CMU: FP16 baseline 24.70% raw, 10.54% adjusted, 4 long outputs, 461.1 MB

**Post-training quantization**

| Method | WER (%) | Adjusted WER (%) | Adjusted change vs FP16 [95% CI] | Long outputs | Theoretical size (MB) | Stored size (MB) |
|---|---|---|---|---|---|---|
| INT8 naive | 14.68% | 10.47% | -0.07 [-0.33, +0.15] ns | 1 | 230.6 | 310.5 |
| FP8 naive | 24.74% | 10.58% | +0.04 [-0.11, +0.19] ns | 4 | 230.6 | 310.5 |
| BnB INT8 | 23.22% | 10.51% | -0.03 [-0.24, +0.16] ns | 3 | 230.6 | 272.1 |
| BnB NF4 | 10.73% | 10.73% | +0.19 [-0.23, +0.63] ns | 0 | 115.3 | 177.6 |
| BnB FP4 | 19.22% | 10.76% | +0.23 [-0.34, +0.73] ns | 2 | 115.3 | 177.6 |
| FP4 naive | 46.84% | 12.54% | +2.00 [+0.97, +3.02] | 11 | 115.3 | 310.5 |
| INT8 percentile | 77.57% | 13.02% | +2.48 [+1.36, +3.70] | 21 | 230.6 | 310.5 |
| FP8 percentile | 76.13% | 13.37% | +2.83 [+1.55, +4.42] | 19 | 230.6 | 310.5 |
| FP4 percentile | 88.05% | 15.21% | +4.67 [+2.90, +6.77] | 26 | 115.3 | 310.5 |
| INT4 percentile | 157.41% | 17.55% | +7.01 [+4.69, +9.48] | 55 | 115.3 | 310.5 |
| INT4 naive | 146.33% | 31.72% | +21.18 [+15.11, +28.75] | 38 | 115.3 | 310.5 |

**Magnitude pruning (per layer)**

| Method | WER (%) | Adjusted WER (%) | Adjusted change vs FP16 [95% CI] | Long outputs | Theoretical size (MB) | Stored size (MB) |
|---|---|---|---|---|---|---|
| Magnitude 0.10 | 20.62% | 10.70% | +0.16 [-0.13, +0.49] ns | 3 | 444.0 | 461.1 |
| Magnitude 0.20 | 10.35% | 10.35% | -0.18 [-0.69, +0.26] ns | 0 | 398.6 | 461.1 |
| Magnitude 0.30 | 12.86% | 9.84% | -0.70 [-1.42, -0.03] | 2 | 353.2 | 461.1 |
| Magnitude 0.40 | 21.50% | 10.59% | +0.06 [-0.80, +0.80] ns | 6 | 307.8 | 461.1 |
| Magnitude 0.45 | 32.18% | 12.45% | +1.91 [+0.02, +4.70] | 13 | 285.1 | 461.1 |
| Magnitude 0.50 | 145.01% | 20.03% | +9.49 [+6.17, +13.09] | 60 | 262.4 | 461.1 |

**Wanda pruning**

| Method | WER (%) | Adjusted WER (%) | Adjusted change vs FP16 [95% CI] | Long outputs | Theoretical size (MB) | Stored size (MB) |
|---|---|---|---|---|---|---|
| Wanda 0.10 | 23.30% | 10.59% | +0.05 [-0.10, +0.23] ns | 3 | 444.1 | 461.1 |
| Wanda 0.20 | 19.12% | 10.65% | +0.12 [-0.42, +0.65] ns | 2 | 398.8 | 461.1 |
| Wanda 0.30 | 20.64% | 10.76% | +0.22 [-0.53, +1.06] ns | 3 | 353.4 | 461.1 |
| Wanda 0.40 | 15.36% | 11.14% | +0.60 [-0.25, +1.64] ns | 1 | 307.9 | 461.1 |
| Wanda 0.45 | 28.08% | 11.70% | +1.16 [-0.12, +2.69] ns | 4 | 285.4 | 461.1 |
| Wanda 0.50 | 12.62% | 12.09% | +1.55 [+0.45, +2.64] | 1 | 262.4 | 461.1 |

**Wanda pruning followed by quantization**

| Method | WER (%) | Adjusted WER (%) | Adjusted change vs FP16 [95% CI] | Long outputs | Theoretical size (MB) | Stored size (MB) |
|---|---|---|---|---|---|---|
| INT8 naive + Wanda 0.10 | 14.78% | 10.57% | +0.03 [-0.24, +0.28] ns | 1 | 239.8 | 310.5 |
| FP8 naive + Wanda 0.10 | 27.55% | 10.59% | +0.05 [-0.11, +0.21] ns | 4 | 239.8 | 310.5 |
| INT4 naive + Wanda 0.10 | 154.97% | 31.78% | +21.24 [+15.46, +28.51] | 37 | 137.6 | 310.5 |
| FP4 naive + Wanda 0.10 | 49.38% | 12.61% | +2.07 [+0.99, +3.15] | 11 | 137.6 | 310.5 |
| BnB INT8 + Wanda 0.10 | 25.38% | 10.61% | +0.08 [-0.15, +0.27] ns | 5 | 239.8 | 272.1 |
| BnB NF4 + Wanda 0.10 | 14.84% | 10.59% | +0.05 [-0.48, +0.52] ns | 1 | 137.6 | 177.6 |
| BnB FP4 + Wanda 0.10 | 19.36% | 10.90% | +0.37 [-0.26, +0.94] ns | 2 | 137.6 | 177.6 |
| INT8 naive + Wanda 0.20 | 19.28% | 10.81% | +0.27 [-0.21, +0.72] ns | 2 | 217.1 | 310.5 |
| FP8 naive + Wanda 0.20 | 14.84% | 10.59% | +0.05 [-0.48, +0.53] ns | 1 | 217.1 | 310.5 |
| INT4 naive + Wanda 0.20 | 144.06% | 30.27% | +19.74 [+14.83, +25.43] | 33 | 126.3 | 310.5 |
| FP4 naive + Wanda 0.20 | 52.57% | 12.65% | +2.11 [+1.02, +3.19] | 13 | 126.3 | 310.5 |
| BnB INT8 + Wanda 0.20 | 14.82% | 10.57% | +0.04 [-0.51, +0.56] ns | 1 | 217.1 | 272.1 |
| BnB NF4 + Wanda 0.20 | 15.00% | 10.75% | +0.21 [-0.44, +0.82] ns | 1 | 126.3 | 177.6 |
| BnB FP4 + Wanda 0.20 | 23.85% | 11.15% | +0.62 [-0.17, +1.41] ns | 3 | 126.3 | 177.6 |
| INT8 naive + Wanda 0.30 | 15.11% | 10.87% | +0.33 [-0.32, +1.02] ns | 1 | 194.5 | 310.5 |
| FP8 naive + Wanda 0.30 | 12.33% | 10.94% | +0.40 [-0.17, +0.99] ns | 1 | 194.5 | 310.5 |
| INT4 naive + Wanda 0.30 | 101.17% | 28.46% | +17.93 [+13.96, +22.08] | 24 | 115.0 | 310.5 |
| FP4 naive + Wanda 0.30 | 47.04% | 12.80% | +2.26 [+1.19, +3.32] | 10 | 115.0 | 310.5 |
| BnB INT8 + Wanda 0.30 | 16.39% | 10.74% | +0.20 [-0.51, +1.02] ns | 2 | 194.5 | 272.1 |
| BnB NF4 + Wanda 0.30 | 15.20% | 10.96% | +0.42 [-0.37, +1.29] ns | 1 | 115.0 | 177.6 |
| BnB FP4 + Wanda 0.30 | 11.40% | 11.40% | +0.86 [-0.01, +1.93] ns | 0 | 115.0 | 177.6 |
| INT8 naive + Wanda 0.40 | 15.31% | 11.07% | +0.53 [-0.32, +1.57] ns | 1 | 171.7 | 310.5 |
| FP8 naive + Wanda 0.40 | 23.73% | 11.07% | +0.53 [-0.36, +1.58] ns | 3 | 171.7 | 310.5 |
| INT4 naive + Wanda 0.40 | 93.56% | 30.02% | +19.48 [+14.58, +24.69] | 23 | 103.6 | 310.5 |
| FP4 naive + Wanda 0.40 | 30.79% | 14.02% | +3.49 [+2.14, +4.84] | 6 | 103.6 | 310.5 |
| BnB INT8 + Wanda 0.40 | 19.59% | 11.14% | +0.61 [-0.20, +1.63] ns | 2 | 171.7 | 272.1 |
| BnB NF4 + Wanda 0.40 | 16.17% | 11.31% | +0.77 [-0.18, +1.81] ns | 2 | 103.6 | 177.6 |
| BnB FP4 + Wanda 0.40 | 19.93% | 11.51% | +0.97 [-0.06, +2.20] ns | 2 | 103.6 | 177.6 |
| INT8 naive + Wanda 0.45 | 23.75% | 11.04% | +0.50 [-0.61, +1.67] ns | 3 | 160.5 | 310.5 |
| FP8 naive + Wanda 0.45 | 21.02% | 11.23% | +0.69 [-0.38, +1.85] ns | 3 | 160.5 | 310.5 |
| INT4 naive + Wanda 0.45 | 87.89% | 31.15% | +20.62 [+15.98, +25.64] | 20 | 98.0 | 310.5 |
| FP4 naive + Wanda 0.45 | 26.47% | 14.53% | +4.00 [+2.47, +5.63] | 4 | 98.0 | 310.5 |
| BnB INT8 + Wanda 0.45 | 27.99% | 11.53% | +0.99 [-0.22, +2.41] ns | 4 | 160.5 | 272.1 |
| BnB NF4 + Wanda 0.45 | 20.78% | 11.69% | +1.15 [+0.06, +2.41] | 4 | 98.0 | 177.6 |
| BnB FP4 + Wanda 0.45 | 13.97% | 11.89% | +1.36 [+0.26, +2.57] | 1 | 98.0 | 177.6 |
| INT8 naive + Wanda 0.50 | 15.00% | 11.85% | +1.31 [+0.21, +2.40] | 1 | 148.9 | 310.5 |
| FP8 naive + Wanda 0.50 | 13.21% | 12.11% | +1.58 [+0.52, +2.63] | 2 | 148.9 | 310.5 |
| INT4 naive + Wanda 0.50 | 128.94% | 31.56% | +21.02 [+15.89, +27.29] | 47 | 92.2 | 310.5 |
| FP4 naive + Wanda 0.50 | 36.34% | 15.45% | +4.91 [+3.29, +6.66] | 8 | 92.2 | 310.5 |
| BnB INT8 + Wanda 0.50 | 12.57% | 12.04% | +1.50 [+0.44, +2.59] | 1 | 148.9 | 272.1 |
| BnB NF4 + Wanda 0.50 | 26.84% | 12.52% | +1.98 [+0.89, +3.10] | 4 | 92.2 | 177.6 |
| BnB FP4 + Wanda 0.50 | 18.69% | 13.04% | +2.51 [+1.32, +3.73] | 4 | 92.2 | 177.6 |

### ✅ Week 19 | MyST: Loop Statistics, Group-Wise 4-bit and Tied-Embedding Controls

**Purpose:** Three questions about the MyST results of Weeks 8 to 15 were open. First, corpus WER of a looping configuration mostly measures how long the loop is, so it does not separate how often a model fails from how badly. Second, naive INT4 and FP4 use one scale per output channel while BnB NF4 and FP4 use blocks of 64 weights [14], so the 4-bit gap between them mixes number format with scale granularity. Third, Whisper ties `proj_out` to the decoder token embedding, and the size figures counted the tied V x d matrix as compressed while the evaluated models left the input embedding in FP16. Week 19 adds one control for each. No new checkpoints were trained and no earlier result changed.

**Scope:** 307 MyST result files re-analysed for loop statistics, 36 new group-wise 4-bit runs (4 checkpoints x INT4, FP4, NF4 x group sizes 32, 64 and 128, dense, no pruning) and 7 new runs with the tied embedding quantized (4 with per-channel INT8 or INT4 and Wanda, 3 dense group-wise runs on Tiny-EN-ours). Every run uses the standard MyST test protocol (3,972 concatenated chunks, beam 5, English normaliser [10]). Each configuration was run once, so there are no intervals.

#### Methods

- **Loop statistics** (`myst_loop_median_analysis.py`) read the normalised prediction files that scripts 18, 21, 22 and 24 already write, so no model was re-run. A loop is the same word repeated at least 20 times in a row, the extreme-repetition criterion of the audit above [21]. Per run the script reports the median and 90th-percentile per-utterance WER, the corpus WER after dropping loop utterances, the share of utterances that loop, the mean number of extra words in a looping output, and the share of all word errors that sit in looping outputs. The denominator is all 3,972 chunks, whereas the Repetition-Loop Audit (MyST) above counts only mismatched chunks.
- **Group-wise quantization** (`18_kid_whisper_ptq_groupwise.py`) stores one FP16 absmax scale per block of g consecutive input weights in each output row and rounds to the nearest level of the format: 15-level INT4, FP4 E2M1, or the NF4 table [14]. It quantizes every `nn.Linear` with at least 256 weights, including `proj_out`, and uses no calibration data. The scales cost 16/g bits per weight (0.5, 0.25 and 0.125 bits at g = 32, 64 and 128).
- **Tied-embedding quantization** (`--quantize_embedding` in scripts 18 and 24) copies the dequantized `proj_out` weight into `decoder.embed_tokens`, so the tied matrix is quantized for both of its uses. Result files carry an `_embq` suffix.
- **Size accounting** uses the formula of the Metrics section, S = 2 N_np + (1 - r) N_p b/8 + N_p/8 bytes, with the parameter counts recomputed from the Whisper architectures [10] (Tiny 37,760,256, Base 72,593,408, Small 241,734,144 and Medium 763,856,896 parameters). The conservative size adds 2 V d bytes for a separate FP16 embedding table, V = 51,864 [23].

#### Loop Frequency and Severity (Magnitude vs Wanda, Tiny-EN-ours and Base-EN-ours)

| Pruning | Sparsity | Model | Corpus WER (%) | Median utt. WER (%) | WER without loop utts (%) | Loop utts (%) | Extra words per loop utt | Loop share of errors (%) |
|---|---|---|---|---|---|---|---|---|
| Magnitude | 40% | Tiny | 146.23 | 58.82 | 85.70 | 10.95 | 276 | 48.2 |
| Magnitude | 40% | Base | 349.83 | 89.66 | 126.89 | 33.38 | 358 | 77.0 |
| Magnitude | 45% | Tiny | 395.55 | 183.94 | 193.78 | 45.34 | 269 | 74.2 |
| Magnitude | 45% | Base | 750.64 | 790.91 | 206.79 | 81.07 | 385 | 95.5 |
| Magnitude | 50% | Tiny | 421.55 | 217.39 | 165.15 | 62.09 | 230 | 87.0 |
| Magnitude | 50% | Base | 731.20 | 787.50 | 101.56 | 78.83 | 391 | 97.6 |
| Wanda | 40% | Tiny | 22.56 | 14.89 | 18.48 | 0.76 | 248 | 18.6 |
| Wanda | 40% | Base | 14.62 | 10.23 | 13.60 | 0.18 | 256 | 7.1 |
| Wanda | 45% | Tiny | 36.75 | 20.37 | 27.10 | 1.71 | 258 | 27.5 |
| Wanda | 45% | Base | 18.33 | 13.16 | 16.06 | 0.35 | 296 | 12.7 |
| Wanda | 50% | Tiny | 114.12 | 36.36 | 59.60 | 8.51 | 306 | 52.5 |
| Wanda | 50% | Base | 26.65 | 20.00 | 22.93 | 0.63 | 265 | 14.5 |

#### Median and Loop Share at the Paper Operating Points

| Model | Configuration | Corpus WER (%) | Median utt. WER (%) | P90 utt. WER (%) | Loop utts (n) | Loop utts (%) |
|---|---|---|---|---|---|---|
| Tiny | FP16 | 14.53 | 10.26 | 28.88 | 12 | 0.30 |
| Base | FP16 | 11.91 | 8.33 | 25.00 | 8 | 0.20 |
| Small | FP16 | 9.16 | 6.06 | 22.64 | 2 | 0.05 |
| Medium | FP16 | 8.94 | 5.88 | 21.95 | 2 | 0.05 |
| Tiny | INT8 naive + Wanda 0.30 | 15.04 | 11.52 | 30.30 | 7 | 0.18 |
| Tiny | BnB NF4 + Wanda 0.10 | 16.46 | 11.91 | 31.48 | 15 | 0.38 |
| Base | INT8 naive + Wanda 0.30 | 12.69 | 8.82 | 25.64 | 7 | 0.18 |
| Base | BnB NF4 + Wanda 0.30 | 13.51 | 9.80 | 27.27 | 6 | 0.15 |
| Small | INT8 naive + Wanda 0.45 | 10.33 | 7.14 | 23.26 | 6 | 0.15 |
| Small | BnB NF4 + Wanda 0.45 | 10.74 | 7.46 | 23.58 | 7 | 0.18 |
| Medium | INT8 naive + Wanda 0.45 | 9.63 | 6.38 | 22.35 | 8 | 0.20 |
| Medium | BnB NF4 + Wanda 0.45 | 9.89 | 6.56 | 22.41 | 9 | 0.23 |

#### Group-Wise 4-bit (dense, WER %)

Per-channel values are the naive INT4 and FP4 runs of Weeks 8 to 10, and the BnB column is BnB NF4 (for the NF4 rows) and BnB FP4 (for the FP4 rows).

| Model (FP16 WER %) | Format | Per-channel | Group 32 | Group 64 | Group 128 | BnB (block 64) |
|---|---|---|---|---|---|---|
| Tiny (14.53) | INT4 | 611.04 | 18.37 | 24.05 | 46.62 | n/a |
| Tiny (14.53) | FP4 | 30.96 | 18.98 | 18.30 | 23.83 | 20.50 |
| Tiny (14.53) | NF4 | n/a | 18.42 | 18.06 | 20.92 | 16.60 |
| Base (11.91) | INT4 | 578.50 | 13.48 | 18.05 | 22.31 | n/a |
| Base (11.91) | FP4 | 42.08 | 12.92 | 13.89 | 15.34 | 15.74 |
| Base (11.91) | NF4 | n/a | 13.32 | 13.04 | 14.27 | 12.82 |
| Small (9.16) | INT4 | 24.81 | 9.61 | 10.05 | 9.96 | n/a |
| Small (9.16) | FP4 | 12.33 | 9.82 | 9.66 | 10.23 | 9.29 |
| Small (9.16) | NF4 | n/a | 9.53 | 9.48 | 9.65 | 9.42 |
| Medium (8.94) | INT4 | 9.20 | 9.18 | 9.00 | 9.11 | n/a |
| Medium (8.94) | FP4 | 9.22 | 9.28 | 9.34 | 8.95 | 8.93 |
| Medium (8.94) | NF4 | n/a | 9.32 | 9.62 | 9.33 | 9.19 |

| Model | FP16 WER (%) | Best group-wise 4-bit setting | WER (%) | Cost over FP16 (pp) |
|---|---|---|---|---|
| Tiny | 14.53 | NF4 group 64 | 18.06 | +3.53 |
| Base | 11.91 | FP4 group 32 | 12.92 | +1.01 |
| Small | 9.16 | NF4 group 64 | 9.48 | +0.32 |
| Medium | 8.94 | FP4 group 128 | 8.95 | +0.01 |

#### Tied-Embedding Quantization

| Model | Quantizer | Wanda sparsity | WER, embedding not quantized (%) | WER, embedding quantized (%) | Wanda only (%) | Theoretical reduction (%) |
|---|---|---|---|---|---|---|
| Tiny | INT8 naive | 30% | 15.04 | 15.31 | 15.07 | 56.64 |
| Small | INT8 naive | 45% | 10.33 | 10.38 | 10.41 | 65.20 |
| Tiny | INT4 naive (per-channel) | 10% | 616.05 | 588.21 | 14.73 | 68.72 |
| Small | INT4 naive (per-channel) | 45% | 26.79 | 276.42 | 10.41 | 78.75 |

The three dense group-wise runs on Tiny-EN-ours below quantize the tied matrix with the same group size and format as the rest of the model (no pruning).

| Format | Group size | Embedding FP16 (%) | Embedding quantized (%) | Increase (pp) | Cost over FP16 with embedding quantized (pp) |
|---|---|---|---|---|---|
| INT4 | 32 | 18.37 | 22.79 | 4.42 | 8.26 |
| FP4 | 64 | 18.30 | 20.41 | 2.11 | 5.88 |
| NF4 | 64 | 18.06 | 20.10 | 2.04 | 5.57 |

#### Size Under Two Accountings

| Model | Configuration | Reduction, paper convention (%) | Reduction, with an extra FP16 embedding table (%) |
|---|---|---|---|
| Tiny | INT8 naive + Wanda 0.30 | 56.7 | 3.9 |
| Tiny | BnB NF4 + Wanda 0.10 | 68.7 | 16.0 |
| Base | INT8 naive + Wanda 0.30 | 57.1 | 20.6 |
| Base | BnB NF4 + Wanda 0.30 | 74.2 | 37.6 |
| Small | INT8 naive + Wanda 0.45 | 65.2 | 48.8 |
| Small | BnB NF4 + Wanda 0.45 | 78.8 | 62.3 |
| Medium | INT8 naive + Wanda 0.45 | 65.7 | 58.8 |
| Medium | BnB NF4 + Wanda 0.45 | 79.4 | 72.4 |

The paper convention values are recomputed from the formula with the nominal sparsity. The paper reports 68.8% for Tiny with BnB NF4 and Wanda 10% because its sizes are rounded to 0.1 MB (22.5 against 72.0 MB); the unrounded formula gives 68.7%.

#### Week 19 Key Findings

1. **The size reversal is about how often and how badly the models loop.** At 45% magnitude sparsity 81.07% of Base test utterances loop against 45.34% for Tiny, the median utterance WER is 790.91% against 183.94%, and a looping Base output carries 385 extra words against 269 [21]. The same ordering holds at 40% (33.38% against 10.95% loop utterances) and 50% (78.83% against 62.09%). Under Wanda at 45% the order reverses: 0.35% of Base and 1.71% of Tiny utterances loop, with medians of 13.16% and 20.37% [26].
2. **Loops are the main failure but not the only one.** Dropping the looping utterances still leaves 206.79% WER for Base and 193.78% for Tiny at 45% magnitude sparsity.
3. **The earlier loop shares use a different denominator.** The 93.1% (Base) and 62.1% (Tiny) at 45% in the Repetition-Loop Audit are shares of mismatched chunks. The shares in this section are shares of all 3,972 chunks, and each set should be quoted with its own denominator.
4. **At the paper operating points the median stays close to the FP16 median.** The eight configurations differ from their FP16 median by 0.49 to 1.65 pp, and at most 0.38% of their utterances loop. Corpus WER and median WER therefore tell the same story wherever a configuration is usable.
5. **Most of the naive INT4 failure was scale granularity.** Per-channel INT4 gives 611.04% on Tiny and 578.50% on Base; with groups of 32 it gives 18.37% and 13.48% [14]. On Small it falls from 24.81% to 9.61%, and on Medium it is 9.20% per channel and 9.18% at group 32 (FP16 8.94%).
6. **The 4-bit cost still shrinks with model size at matched granularity.** The best of the nine group-wise settings costs 3.53 pp on Tiny, 1.01 pp on Base, 0.32 pp on Small and 0.01 pp on Medium over FP16.
7. **Format matters at coarse groups and fades with size.** At group 128 INT4 exceeds NF4 by 25.70 pp on Tiny, 8.04 pp on Base and 0.31 pp on Small, and is 0.22 pp below NF4 on Medium.
8. **Group-wise NF4 at group 64 trails BnB NF4 by 1.46, 0.22, 0.06 and 0.43 pp** on Tiny, Base, Small and Medium. BnB leaves the tied output matrix in FP16 while the group-wise script quantizes it, but the Medium difference does not follow the embedding share of the weights (52.7%, 36.6%, 16.5% and 7.0%), so the gap is not attributed to it.
9. **Quantizing the tied embedding is nearly free at 8 bits and costly at 4 bits.** INT8 raises WER from 15.04% to 15.31% on Tiny (Wanda 30%) and from 10.33% to 10.38% on Small (Wanda 45%). Per-channel INT4 on Small (Wanda 45%) goes from 26.79% to 276.42%. Tiny with per-channel INT4 collapses with and without it (616.05% and 588.21%), so that pair says nothing about the embedding. At group-wise 4 bits the cost on Tiny-EN-ours is not small: quantizing the tied matrix adds 4.42 pp for INT4 with g = 32, 2.11 pp for FP4 and 2.04 pp for NF4 with g = 64, so the best of these three settings costs 5.57 pp over FP16 (NF4, g = 64) instead of 3.53 pp.
10. **The size figures depend on the embedding.** Adding a separate FP16 embedding table lowers the INT8 reductions from 56.7% to 3.9% (Tiny, Wanda 30%), 57.1% to 20.6% (Base, Wanda 30%), 65.2% to 48.8% (Small, Wanda 45%) and 65.7% to 58.8% (Medium, Wanda 45%), and the NF4 reductions from 68.7% to 16.0% (Tiny, Wanda 10%), 74.2% to 37.6% (Base, Wanda 30%), 78.8% to 62.3% (Small, Wanda 45%) and 79.4% to 72.4% (Medium, Wanda 45%). The gap is largest for Tiny, whose embedding is 52.7% of its weights. For INT8 the paper convention is reachable by storing the tied matrix once as an INT8 table, at the WER cost in finding 9 [23]. For 4-bit quantizers the tied matrix costs a further 2.04 to 4.42 pp on Tiny-EN-ours (dense), and its combination with pruning was not run.

### ✅ Week 20 | MyST: GPTQ, AWQ, HAWQ-Style and SparseGPT Baselines

**Purpose:** The compression pipeline of Weeks 8 to 19 uses block-wise round-to-nearest (RTN) quantization and Wanda pruning [14, 26]. Both need no weight update and, for quantization, no calibration data. This week puts them next to the standard calibration-based alternatives under identical conditions: GPTQ [29] and AWQ [30] for 4-bit quantization, a HAWQ-style Hessian-aware mixed-precision allocation [31, 32] for bit allocation, and SparseGPT [33] for pruning. The questions are how much each method gains over the simpler one at the same number of bits or the same sparsity, on which checkpoints, and at what cost.

**Scope:** 143 new MyST runs: 1 RTN anchor (Tiny), 12 GPTQ, 12 AWQ (plus 3 Tiny AWQ reruns), 27 HAWQ-style (Tiny, Base and Small; 3 allocation rules x 3 budgets each), 24 SparseGPT (4 checkpoints x 6 sparsities), 8 Wanda-mask-plus-update runs (30% and 50%) 16 joint prune-and-quantize runs (SparseGPT mask and Wanda mask, 30% and 50%, NF4 g64, 4 checkpoints) 24 sequential prune-then-RTN runs (three pruning variants, same sparsities and format) and 16 quantize-then-prune runs (RTN or GPTQ first, 30% and 50%, NF4 g64, 4 checkpoints). Every run uses the standard MyST test protocol (3,972 concatenated chunks, beam 5, English normaliser) and the same four English-only checkpoints as the paper. FP16 WER is 14.53% (Tiny), 11.91% (Base), 9.16% (Small) and 8.94% (Medium).

#### Methods

All four methods are implemented in the same fake-quantization framework as the earlier group-wise runs (`baselines/` folder: `25_gptq_awq_baselines.py`, `26_hawq_mixed_precision.py`, `27_sparsegpt.py`, with shared code in `baseline_common.py` and `awq_lib.py`). They quantize or prune every `nn.Linear` with at least 256 weights, including `proj_out`, and evaluate through the same pipeline as scripts 18 and 24. They use the same 256 calibration clips as the Wanda runs (MyST filtered training data, seed 42), with the calibration labels tokenised exactly as in the Wanda script so that the calibration inputs are identical.

- **Storage and bits.** 4-bit weights use the INT4 or NF4 grid [14] with one FP16 absmax scale per block of g input weights, the storage of script 18. A block size of 64 costs 4 + 16/64 = 4.25 bits per weight and per-channel scales cost 4.01 to 4.04 bits. GPTQ, AWQ and RTN therefore have the same bits per weight at a given block size and differ only in how the codes and scales are chosen.
- **RTN anchor.** The RTN path of the new code reproduces the group-wise INT4 g64 result of script 18 exactly on Tiny (24.05%).
- **GPTQ** [29] quantizes each layer column by column and pushes the rounding error onto the remaining columns through the inverse of the layer Hessian H = 2 E[x x^T] collected from the calibration clips (damping 1% of the mean diagonal, blocks of 128 columns, no act-order, each layer calibrated independently on the FP16 activations). The block scale is fixed from the already updated weights when the sweep reaches the block.
- **AWQ** [30] searches a per-input-channel scale s = mean|x|^alpha (alpha on a 20-point grid on [0, 1)) that minimises the layer output error of the block-quantized weight, then searches a per-row, per-block clipping factor. The scale 1/s must be folded into the producing operation. In Whisper this is exact for the LayerNorm to q/k/v, LayerNorm to fc1, LayerNorm to cross-attention q, v_proj to out_proj and final LayerNorm to `proj_out` paths, and not for `fc2` (GELU output) or the cross-attention k and v (shared encoder output). The runs use this deployable scope, so `fc2` and the cross-attention k and v are quantized with RTN plus clipping. The scale search used 4,096 sampled activation rows per layer and the clipping search used the first 512 of them (rows are stored in clip order, so these are the first 32 clips).
- **HAWQ-style** allocation [31, 32] estimates the Hessian trace of the teacher-forced cross-entropy for every layer with Hutchinson's estimator [34] (64 calibration clips, 4 Rademacher probes per clip, fp32), scores each layer as Omega = Tr(H)/n x ||Q(W) - W||^2, and gives 8 bits (INT8, block 64) to the layers with the largest gain per extra bit until the average-bit budget is used; all other layers use NF4 g64. There is no quantization-aware training, which is part of the published method [31], so this is the allocation step only. Two controls use the same budget: perturbation only (no Hessian) and random layers (seed 0). Tiny and Base use exact Hessian-vector products by double back-propagation. Small does not fit in 7.61 GB that way, so its traces use central finite differences of two gradients, (g(w+u) - g(w-u))/2 with a step of 1e-3 times the RMS of each weight tensor, which agrees with the exact product to about 1e-4 relative error on a small Whisper test model. Medium was not run because its fp32 trace does not fit on the GPU. Layers with a non-positive trace estimate are given zero gain.
- **SparseGPT** [33] uses the same column sweep as GPTQ, with the mask chosen per block of 128 columns from the saliency w^2 / [H^-1]_jj^2 and the surviving weights updated to compensate (damping 1%). Sparsity is uniform per layer like the Wanda runs; the achieved sparsity equals the target to within 5e-6 in all 24 runs.
- **Mask versus update ablation.** The Wanda saliency mask [26] is combined with the SparseGPT weight update [33] (`--mask_source wanda`), so that the effect of the mask (Wanda or SparseGPT, same update) and the effect of the update (with or without, same Wanda mask) can be read separately. Run at 30% and 50% sparsity.
- **Joint prune-and-quantize in one sweep.** The same column sweep that applies the SparseGPT update also rounds each weight to NF4 with block-64 scales [14, 29, 33] (`--joint_fmt nf4 --group 64`), so the update compensates the pruning and the quantization error together. The mask comes either from SparseGPT or from Wanda. The reported zero fraction of these models is above the target sparsity (by 0.2 to 4.7 pp) because the NF4 grid contains an exact zero, so some quantized weights are zero; this is not additional pruning. Theoretical sizes use the target sparsity, 4.25 bits per surviving weight and a 1-bit mask per prunable weight.
- **Sequential prune-then-RTN baselines.** Matched two-step controls for the joint runs: prune with the same mask and update (SparseGPT mask, Wanda mask plus update) or with the Wanda mask alone (no update, as in Weeks 11 to 19), then round the FP16 pruned weights to NF4 with block-64 scales by plain RTN (`--post_rtn_fmt nf4 --group 64`, with `--no_update` for the mask-only variant). Sparsity, format and bits per surviving weight (4.25) are identical to the joint runs, so the only difference is one sweep against two steps. Pruned weights stay exactly zero because the NF4 grid contains zero [14, 26, 33].
- **Quantize-then-prune (reverse order).** The model is first rounded to NF4 g64 by plain RTN or by GPTQ [29], then pruned with the Wanda mask [26] computed from the quantized weights and the quantized model's activations, with no weight update (`--quant_first rtn|gptq --mask_source wanda --no_update`), so the surviving weights stay on the grid and the original block scales are kept. Weights that the quantizer already rounded to zero count toward the target sparsity, so the final zero fraction is close to the target (0.302 to 0.312 at 30% and 0.500 to 0.504 at 50%), whereas in the prune-first and joint runs rounding adds zeros (final fraction up to 4.7 pp above the target); this favours the quantize-first runs and makes their disadvantage below conservative [14, 26, 29].

#### GPTQ and AWQ against RTN (dense, WER %)

*RTN values for g64 are the group-wise runs of Week 19; the per-channel RTN values are the naive INT4 runs of Weeks 8 to 10. Medium GPTQ and AWQ ran with batch size 1.*

| Model (FP16 WER %) | Setting | Bits/weight | RTN | GPTQ | GPTQ vs RTN | AWQ | AWQ vs RTN |
|---|---|---|---|---|---|---|---|
| Tiny (14.53) | INT4 g64 | 4.25 | 24.05 | 20.13 | -3.92 | 37.46 | +13.41 |
| Tiny (14.53) | NF4 g64 | 4.25 | 18.06 | 15.42 | -2.64 | 19.67 | +1.61 |
| Tiny (14.53) | INT4 per-channel | 4.04 | 611.04 | 47.25 | -563.79 | 129.15 | -481.89 |
| Base (11.91) | INT4 g64 | 4.25 | 18.05 | 13.23 | -4.82 | 17.21 | -0.84 |
| Base (11.91) | NF4 g64 | 4.25 | 13.04 | 12.36 | -0.68 | 13.11 | +0.07 |
| Base (11.91) | INT4 per-channel | 4.03 | 578.50 | 82.72 | -495.78 | 232.17 | -346.33 |
| Small (9.16) | INT4 g64 | 4.25 | 10.05 | 9.69 | -0.36 | 10.48 | +0.43 |
| Small (9.16) | NF4 g64 | 4.25 | 9.48 | 9.64 | +0.16 | 10.23 | +0.75 |
| Small (9.16) | INT4 per-channel | 4.02 | 24.81 | 24.62 | -0.19 | 186.02 | +161.21 |
| Medium (8.94) | INT4 g64 | 4.25 | 9.00 | 9.21 | +0.21 | 9.12 | +0.12 |
| Medium (8.94) | NF4 g64 | 4.25 | 9.62 | 9.03 | -0.59 | 9.56 | -0.06 |
| Medium (8.94) | INT4 per-channel | 4.01 | 9.20 | 9.34 | +0.14 | 9.43 | +0.23 |

*Cost over FP16 (pp), at the settings tested here and for the best group-wise RTN setting of Week 19 (nine settings: INT4, FP4 and NF4 at g32, g64 and g128):*

| Model | FP16 | RTN NF4 g64 | GPTQ NF4 g64 | AWQ NF4 g64 | Best tested GPTQ | Best tested AWQ | Best group-wise RTN of nine (script 18) |
|---|---|---|---|---|---|---|---|
| Tiny | 14.53 | +3.53 | +0.89 | +5.14 | +0.89 (NF4 G64) | +5.14 (NF4 G64) | +3.53 |
| Base | 11.91 | +1.13 | +0.45 | +1.20 | +0.45 (NF4 G64) | +1.20 (NF4 G64) | +1.01 |
| Small | 9.16 | +0.32 | +0.48 | +1.07 | +0.48 (NF4 G64) | +1.07 (NF4 G64) | +0.32 |
| Medium | 8.94 | +0.68 | +0.09 | +0.62 | +0.09 (NF4 G64) | +0.18 (INT4 G64) | +0.01 |

#### HAWQ-Style Mixed Precision (NF4 g64 for 4-bit layers, WER %)

| Model | Budget (bits, excl. scales) | Bits/weight incl. scales | 8-bit share of weights (%) | HAWQ | Perturbation only | Random | HAWQ vs perturbation | HAWQ vs random |
|---|---|---|---|---|---|---|---|---|
| Tiny | 4.50 | 4.74 | 12.1 | 16.89 | 16.60 | 17.17 | +0.29 | -0.28 |
| Tiny | 5.00 | 5.24 | 24.7 | 15.73 | 16.49 | 16.50 | -0.76 | -0.77 |
| Tiny | 6.00 | 6.06 | 45.3 | 15.40 | 15.40 | 15.40 | 0.00 | 0.00 |
| Base | 4.50 | 4.74 | 12.3 | 12.24 | 12.71 | 12.95 | -0.47 | -0.71 |
| Base | 5.00 | 5.25 | 24.9 | 12.24 | 13.19 | 13.07 | -0.95 | -0.83 |
| Base | 6.00 | 6.24 | 49.9 | 11.71 | 12.95 | 12.28 | -1.24 | -0.57 |
| Small | 4.50 | 4.75 | 12.4 | 9.57 | 9.33 | 9.26 | +0.24 | +0.31 |
| Small | 5.00 | 5.25 | 24.9 | 9.33 | 9.32 | 9.31 | +0.01 | +0.02 |
| Small | 6.00 | 6.25 | 49.9 | 9.09 | 9.33 | 9.27 | -0.24 | -0.18 |

*Same WER against bits per weight, with uniform 4-bit RTN and GPTQ for reference:*

| Model | RTN NF4 g64 (4.25 bits) | GPTQ NF4 g64 (4.25 bits) | HAWQ 4.5 | HAWQ 5.0 | HAWQ 6.0 |
|---|---|---|---|---|---|
| Tiny | 18.06 | 15.42 | 16.89 (4.74 bits) | 15.73 (5.24 bits) | 15.40 (6.06 bits) |
| Base | 13.04 | 12.36 | 12.24 (4.74 bits) | 12.24 (5.25 bits) | 11.71 (6.24 bits) |
| Small | 9.48 | 9.64 | 9.57 (4.75 bits) | 9.33 (5.25 bits) | 9.09 (6.25 bits) |

*Trace diagnostics (the embedding share is the share of the quantized weights that belongs to `proj_out`):*

| Model | Trace method | Layers | Non-positive traces | Spread of normalised trace (max/min of positive) | Embedding share of quantised weights (%) | Highest normalised trace |
|---|---|---|---|---|---|---|
| Tiny | Hutchinson (double back-prop) | 65 | 6 (9.2%) | 3.2e+02 | 54.7 | encoder.layers.0.self_attn.out_proj |
| Base | Hutchinson (double back-prop) | 97 | 12 (12.4%) | 6.2e+02 | 37.6 | encoder.layers.0.self_attn.out_proj |
| Small | Hutchinson (finite-difference Hv) | 193 | 80 (41.5%) | 9.5e+03 | 16.7 | encoder.layers.0.self_attn.v_proj |

#### SparseGPT against Wanda and Magnitude (WER %)

*Magnitude and Wanda values are from Weeks 11 to 14.*

| Model (FP16) | Sparsity | Magnitude | Wanda | SparseGPT | SparseGPT vs Wanda |
|---|---|---|---|---|---|
| Tiny (14.53) | 10% | 14.21 | 14.73 | 14.72 | -0.01 |
| Tiny (14.53) | 20% | 14.17 | 14.16 | 14.12 | -0.04 |
| Tiny (14.53) | 30% | 21.27 | 15.07 | 15.86 | +0.79 |
| Tiny (14.53) | 40% | 146.23 | 22.56 | 19.01 | -3.55 |
| Tiny (14.53) | 45% | 395.55 | 36.75 | 27.46 | -9.29 |
| Tiny (14.53) | 50% | 421.55 | 114.12 | 39.83 | -74.29 |
| Base (11.91) | 10% | 11.81 | 11.62 | 12.22 | +0.60 |
| Base (11.91) | 20% | 12.63 | 11.81 | 11.66 | -0.15 |
| Base (11.91) | 30% | 14.24 | 12.49 | 12.16 | -0.33 |
| Base (11.91) | 40% | 349.83 | 14.62 | 13.83 | -0.79 |
| Base (11.91) | 45% | 750.64 | 18.33 | 16.01 | -2.32 |
| Base (11.91) | 50% | 731.20 | 26.65 | 18.89 | -7.76 |
| Small (9.16) | 10% | 9.01 | 9.28 | 9.27 | -0.01 |
| Small (9.16) | 20% | 9.16 | 9.58 | 9.13 | -0.45 |
| Small (9.16) | 30% | 9.34 | 10.28 | 9.23 | -1.05 |
| Small (9.16) | 40% | 11.00 | 10.12 | 9.64 | -0.48 |
| Small (9.16) | 45% | 18.06 | 10.41 | 10.07 | -0.34 |
| Small (9.16) | 50% | 279.78 | 12.01 | 32.52 | +20.51 |
| Medium (8.94) | 10% | 8.90 | 9.28 | 8.94 | -0.34 |
| Medium (8.94) | 20% | 8.92 | 9.04 | 9.09 | +0.05 |
| Medium (8.94) | 30% | 8.88 | 9.06 | 8.99 | -0.07 |
| Medium (8.94) | 40% | 21.25 | 9.57 | 9.32 | -0.25 |
| Medium (8.94) | 45% | 200.93 | 9.64 | 9.24 | -0.40 |
| Medium (8.94) | 50% | 99.99 | 10.23 | 10.09 | -0.14 |

*Highest sparsity level whose WER is within 1.0 pp of FP16:*

| Model | Wanda | SparseGPT |
|---|---|---|
| Tiny | 30% | 20% |
| Base | 30% | 30% |
| Small | 40% | 45% |
| Medium | 45% | 45% |

*Wall-clock cost on the GPU used (mean over the runs of each method; includes the calibration forward passes):*

| Method | Tiny | Base | Small | Medium |
|---|---|---|---|---|
| SparseGPT (calibration + pruning, minutes, mean of six runs) | 0.1 | 0.2 | 0.7 | 2.6 |
| GPTQ (calibration + quantization, minutes, mean of three runs) | 0.2 | 0.2 | 0.7 | 2.6 |
| AWQ (calibration + search + quantization, minutes, mean of three runs) | 0.1 | 0.2 | 0.4 | 0.9 |

#### Mask versus Update Ablation (30% and 50% sparsity, WER %)

*Wanda values are from Weeks 11 to 14. "Update effect" is Wanda mask with update minus Wanda mask without it; "mask effect" is Wanda mask minus SparseGPT mask, both with the SparseGPT update. Negative means lower WER.*

| Model | Sparsity | Wanda (no update) | SparseGPT mask + update | Wanda mask + update | Update effect (Wanda mask) | Mask effect (same update) |
|---|---|---|---|---|---|---|
| Tiny | 30% | 15.07 | 15.86 | 14.97 | -0.10 | -0.89 |
| Tiny | 50% | 114.12 | 39.83 | 31.33 | -82.79 | -8.50 |
| Base | 30% | 12.49 | 12.16 | 12.17 | -0.32 | +0.01 |
| Base | 50% | 26.65 | 18.89 | 17.51 | -9.14 | -1.38 |
| Small | 30% | 10.28 | 9.23 | 9.35 | -0.93 | +0.12 |
| Small | 50% | 12.01 | 32.52 | 10.55 | -1.46 | -21.97 |
| Medium | 30% | 9.06 | 8.99 | 8.95 | -0.11 | -0.04 |
| Medium | 50% | 10.23 | 10.09 | 9.76 | -0.47 | -0.33 |

#### Joint Pruning and Quantization in One Sweep (NF4 g64, 4.25 bits per surviving weight, WER %)

*Joint runs prune and round to NF4 g64 in the same sweep. The dense NF4 g64 references are the Week 19 RTN runs and the GPTQ runs of this week. Sizes are theoretical (target sparsity, 1-bit mask).*

| Model | Sparsity | FP16 | NF4 g64 dense: RTN / GPTQ | Prune only: SparseGPT / Wanda mask + update | Joint NF4 g64: SparseGPT mask / Wanda mask | Theoretical size, MB (FP16 size, ratio) |
|---|---|---|---|---|---|---|
| Tiny | 30% | 14.53 | 18.06 / 15.42 | 15.86 / 14.97 | 17.44 / 16.55 | 19.80 (72.0, 3.6x) |
| Tiny | 50% | 14.53 | 18.06 / 15.42 | 39.83 / 31.33 | 44.65 / 33.76 | 16.11 (72.0, 4.5x) |
| Base | 30% | 11.91 | 13.04 / 12.36 | 12.16 / 12.17 | 12.85 / 13.34 | 37.26 (138.5, 3.7x) |
| Base | 50% | 11.91 | 13.04 / 12.36 | 18.89 / 17.51 | 16.10 / 17.34 | 30.11 (138.5, 4.6x) |
| Small | 30% | 9.16 | 9.48 / 9.64 | 9.23 / 9.35 | 9.90 / 9.45 | 119.88 (461.1, 3.8x) |
| Small | 50% | 9.16 | 9.48 / 9.64 | 32.52 / 10.55 | 10.17 / 10.26 | 95.77 (461.1, 4.8x) |
| Medium | 30% | 8.94 | 9.62 / 9.03 | 8.99 / 8.95 | 8.93 / 9.15 | 370.71 (1456.9, 3.9x) |
| Medium | 50% | 8.94 | 9.62 / 9.03 | 10.09 / 9.76 | 9.89 / 9.50 | 293.93 (1456.9, 5.0x) |

*Marginal effects (pp):*

| Model | Sparsity | Quantization added to pruned model (SparseGPT / Wanda mask) | Cost over FP16, best joint | Cost over GPTQ NF4 g64, best joint |
|---|---|---|---|---|
| Tiny | 30% | +1.58 / +1.58 | +2.02 | +1.13 |
| Tiny | 50% | +4.82 / +2.43 | +19.23 | +18.34 |
| Base | 30% | +0.69 / +1.17 | +0.94 | +0.49 |
| Base | 50% | -2.79 / -0.17 | +4.19 | +3.74 |
| Small | 30% | +0.67 / +0.10 | +0.29 | -0.19 |
| Small | 50% | -22.35 / -0.29 | +1.01 | +0.53 |
| Medium | 30% | -0.06 / +0.20 | -0.01 | -0.10 |
| Medium | 50% | -0.20 / -0.26 | +0.56 | +0.47 |

#### Joint Sweep against Prune-then-RTN (NF4 g64, 4.25 bits per surviving weight, WER %)

*Same mask, same update, same format; the left three columns prune first and round afterwards, the right two do both in one sweep. "Wanda, then RTN" is the pipeline of Weeks 11 to 19 at block size 64.*

| Model | Sparsity | Wanda, then RTN | SparseGPT, then RTN | Wanda mask + update, then RTN | Joint, SparseGPT mask | Joint, Wanda mask |
|---|---|---|---|---|---|---|
| Tiny | 30% | 18.42 | 20.90 | 19.00 | 17.44 | 16.55 |
| Tiny | 50% | 117.86 | 51.92 | 42.81 | 44.65 | 33.76 |
| Base | 30% | 14.12 | 13.36 | 14.50 | 12.85 | 13.34 |
| Base | 50% | 30.01 | 17.54 | 17.95 | 16.10 | 17.34 |
| Small | 30% | 9.76 | 9.78 | 9.46 | 9.90 | 9.45 |
| Small | 50% | 11.19 | 10.40 | 10.16 | 10.17 | 10.26 |
| Medium | 30% | 9.37 | 9.25 | 9.10 | 8.93 | 9.15 |
| Medium | 50% | 10.07 | 9.91 | 9.72 | 9.89 | 9.50 |

*Differences (pp; negative means the joint sweep has lower WER):*

| Model | Sparsity | Joint minus two-step, SparseGPT mask | Joint minus two-step, Wanda mask + update | Best joint minus Wanda then RTN | Cost over FP16, Wanda then RTN | Cost over FP16, best joint |
|---|---|---|---|---|---|---|
| Tiny | 30% | -3.46 | -2.45 | -1.87 | +3.89 | +2.02 |
| Tiny | 50% | -7.27 | -9.05 | -84.10 | +103.33 | +19.23 |
| Base | 30% | -0.51 | -1.16 | -1.27 | +2.21 | +0.94 |
| Base | 50% | -1.44 | -0.61 | -13.91 | +18.10 | +4.19 |
| Small | 30% | +0.12 | -0.01 | -0.31 | +0.60 | +0.29 |
| Small | 50% | -0.23 | +0.10 | -1.02 | +2.03 | +1.01 |
| Medium | 30% | -0.32 | +0.05 | -0.44 | +0.43 | -0.01 |
| Medium | 50% | -0.02 | -0.22 | -0.57 | +1.13 | +0.56 |

#### Quantize-then-Prune against Prune-then-Quantize (NF4 g64, WER %)

*"Wanda, then RTN" prunes first with the Wanda mask alone and rounds afterwards; the two quantize-first columns round first and then apply the same Wanda mask rule to the quantized weights. All use no weight update, so they differ only in the order. The joint column is the best of the two joint masks. The last two columns of the second table use the Wanda-alone runs of Weeks 11 to 14 (FP16) as reference.*

| Model | Sparsity | Prune first: Wanda, then RTN | Quantize first: RTN, then Wanda mask | Quantize first: GPTQ, then Wanda mask | Joint sweep, best mask | Zero fraction, prune first / quantize first |
|---|---|---|---|---|---|---|
| Tiny | 30% | 18.42 | 22.68 | 20.68 | 16.55 | 0.337 / 0.304 |
| Tiny | 50% | 117.86 | 215.80 | 150.76 | 33.76 | 0.517 / 0.500 |
| Base | 30% | 14.12 | 14.83 | 13.93 | 12.85 | 0.333 / 0.304 |
| Base | 50% | 30.01 | 54.68 | 41.16 | 16.10 | 0.515 / 0.502 |
| Small | 30% | 9.76 | 9.72 | 9.77 | 9.45 | 0.316 / 0.305 |
| Small | 50% | 11.19 | 12.62 | 13.12 | 10.17 | 0.504 / 0.500 |
| Medium | 30% | 9.37 | 9.35 | 9.10 | 8.93 | 0.318 / 0.312 |
| Medium | 50% | 10.07 | 11.17 | 10.92 | 9.50 | 0.507 / 0.504 |

*Differences (pp):*

| Model | Sparsity | Quantize-first RTN minus prune-first | GPTQ-first minus RTN-first | GPTQ-first minus prune-first | Quantization cost after pruning (Wanda, then RTN, minus Wanda alone) | Pruning cost after quantization (RTN-first minus Wanda alone) |
|---|---|---|---|---|---|---|
| Tiny | 30% | +4.26 | -2.00 | +2.26 | +3.35 | +7.61 |
| Tiny | 50% | +97.94 | -65.04 | +32.90 | +3.74 | +101.68 |
| Base | 30% | +0.71 | -0.90 | -0.19 | +1.63 | +2.34 |
| Base | 50% | +24.67 | -13.52 | +11.15 | +3.36 | +28.03 |
| Small | 30% | -0.04 | +0.05 | +0.01 | -0.52 | -0.56 |
| Small | 50% | +1.43 | +0.50 | +1.93 | -0.82 | +0.61 |
| Medium | 30% | -0.02 | -0.25 | -0.27 | +0.31 | +0.29 |
| Medium | 50% | +1.10 | -0.25 | +0.85 | -0.16 | +0.94 |

#### Week 20 Key Findings

1. **GPTQ lowers the 4-bit cost where there is room, and not elsewhere.** At matched settings GPTQ is below RTN in 6 of 8 group-wise comparisons. On Tiny the NF4 g64 cost over FP16 falls from 3.53 to 0.89 pp (18.06% to 15.42%) and INT4 g64 from 24.05% to 20.13%; on Base NF4 g64 falls from 13.04% to 12.36% (cost 0.45 pp) and INT4 g64 from 18.05% to 13.23% [29]. On Small and Medium the differences from RTN lie between -0.59 and +0.21 pp with no consistent sign (Small NF4 +0.16, Medium INT4 +0.21, Medium NF4 -0.59), and the RTN cost on these two models is already 0.32 and 0.01 pp at its best setting.
2. **GPTQ does not remove the granularity problem.** With per-channel scales GPTQ reduces INT4 from 611.04% to 47.25% on Tiny and from 578.50% to 82.72% on Base, which is still 3.3 and 6.9 times the FP16 WER, while plain RTN NF4 at group 64 (4.25 bits) reaches 18.06% and 13.04%. The roughly 0.2 bits per weight spent on block scales buy more than the error compensation does. On Small and Medium per-channel GPTQ is within 0.2 pp of per-channel RTN (24.62% against 24.81%, 9.34% against 9.20%) [29].
3. **AWQ, as implemented here, does not improve on RTN.** Its WER is lower than RTN in 2 of 8 group-wise comparisons and higher in the other 6, by up to 13.41 pp on Tiny INT4 g64 (37.46% against 24.05%). With per-channel scales it lowers Tiny and Base (611.04% to 129.15% and 578.50% to 232.17%) but raises Small from 24.81% to 186.02%. The searched exponents are small (mean alpha 0.08 to 0.27) [30]. A rerun on Tiny with the clipping search sampling rows across all 256 calibration clips gives the same picture (INT4 g64 38.47%, NF4 g64 20.41%, against 37.46% and 19.67% with the first-512-row sampling and 24.05% and 18.06% for RTN), so the sampling was not the cause. With the clipping search switched off, INT4 g64 is 27.41%: clipping accounts for about 11 pp of the AWQ result, and the scale search alone is still 3.36 pp above RTN. The alpha grid includes alpha = 0, which is plain RTN, so the search can only lower the layer output error on the calibration activations; the WER increase shows that this layer-wise objective does not predict WER for Tiny in this setting [29, 30].
4. **Hessian-aware allocation beats both controls on Base, partly on Tiny, and not on Small.** On Base the HAWQ-style allocation is below the perturbation-only and random allocations at all three budgets (by 0.47 to 1.24 pp against perturbation, 0.57 to 0.83 pp against random). On Tiny it is better at 5.0 bits (0.76 and 0.77 pp), tied at 6.0 and mixed at 4.5 (+0.29 against perturbation, -0.28 against random). On Small the three rules are within 0.31 pp of each other at 4.5 and 5.0 bits and HAWQ is 0.24 and 0.18 pp lower at 6.0 [32].
5. **At equal bits, GPTQ is the more efficient route.** GPTQ NF4 g64 at 4.25 bits (Tiny 15.42%, Base 12.36%) matches the HAWQ-style result at 6.06 bits on Tiny (15.40%) and is within 0.12 pp of the 4.74-bit HAWQ-style result on Base (12.24%). Relative to uniform RTN NF4 at 4.25 bits, the HAWQ-style allocation at 4.5 bits improves Tiny (18.06% to 16.89%) and Base (13.04% to 12.24%) and does not improve Small (9.48% to 9.57%) [31, 32].
6. **The embedding limits the budget on Tiny.** `proj_out` holds 54.7% of the quantized weights on Tiny, so a 6.0-bit budget cannot give it 8 bits. All three allocation rules then choose the same 64 other layers (overlap 1.00) and give 15.40%. On Base the embedding is 37.6% and receives 8 bits at the 6.0-bit budget under both Hessian-based and perturbation-based rules [32].
7. **The bits go to the attention projections.** The largest normalised traces belong to v_proj and out_proj projections, mostly in the first layers of the encoder and decoder, in all three models, and the 8-bit sets consist mainly of encoder self-attention, decoder self-attention and cross-attention projections. The Hessian-based and perturbation-based 8-bit sets overlap little (Jaccard 0.05 to 0.40 on all nine allocations except the Tiny 6.0-bit case) [31, 32].
8. **The Small traces are less reliable.** 41.5% of the Small trace estimates are non-positive against 9.2% (Tiny) and 12.4% (Base), and the normalised traces span 9.5e+03 against 3.2e+02 and 6.2e+02. This is consistent with the finite-difference estimates on Small being noisier, and the Small allocation result should be read with that in mind [34].
9. **SparseGPT is below Wanda in 20 of 24 settings, with the large differences at the sparsities where Wanda starts to fail.** The differences of at least 1 pp are Tiny 40% (-3.55), 45% (-9.29) and 50% (-74.29), Base 45% (-2.32) and 50% (-7.76), Small 30% (-1.05) and Small 50% (+20.51). At 50% sparsity SparseGPT gives 39.83% against 114.12% (Tiny), 18.89% against 26.65% (Base) and 10.09% against 10.23% (Medium), but 32.52% against 12.01% on Small [26, 33]; with the Wanda mask and the same update Small is 10.55%, and the joint run with the SparseGPT mask is 10.17% (Findings 13 and 16).
10. **SparseGPT softens the cliff but does not move the operating points much.** The highest sparsity within 1.0 pp of FP16 is the same for Base (30%) and Medium (45%), higher for Small (45% against 40%) and lower for Tiny (20% against 30%, where SparseGPT is 0.79 pp above Wanda at 30%) [26, 33].
11. **Calibration cost is small at these scales.** SparseGPT calibration plus pruning takes 0.1 minutes on Tiny and 2.6 minutes on Medium, GPTQ 0.2 and 2.6 minutes and AWQ 0.1 and 0.9 minutes on the GPU used. No Wanda timing is part of this comparison [26, 29, 30, 33].
12. **The weight update, not the mask, rescues Wanda at high sparsity.** Adding the SparseGPT update to the Wanda mask lowers WER at 50% from 114.12% to 31.33% on Tiny, 26.65% to 17.51% on Base, 12.01% to 10.55% on Small and 10.23% to 9.76% on Medium. At 30% the change is at most 0.93 pp (Small), 0.32 pp on Base and 0.10 to 0.11 pp on Tiny and Medium [26, 33].
13. **With the update held fixed, the Wanda mask is as good as or better than SparseGPT's own mask.** At 50% it gives lower WER on all four checkpoints (by 8.50, 1.38, 21.97 and 0.33 pp on Tiny, Base, Small and Medium), and at 30% it is within 0.89 pp (Tiny 14.97% against 15.86%, Base 12.17% against 12.16%, Small 9.35% against 9.23%, Medium 8.95% against 8.99%). The Small 50% collapse of SparseGPT (32.52%) is therefore not caused by the weight update, but it is also not a property of SparseGPT's mask alone: the same mask in the joint run gives 10.17% (Finding 16). Its cause is not identified here [26, 33].
14. **The layer-wise error does not predict WER.** The reconstruction error logged by the pruning sweep is lower for the SparseGPT mask than for the Wanda mask in 16 of 16 paired comparisons (prune-only and joint, 30% and 50%), yet the Wanda mask gives the lower WER in 10 of 16. This is the same pattern as the AWQ result in Finding 3, where an objective minimised layer by layer lowered the calibration error but not the WER [29, 30, 33].
15. **Joint compression is nearly free on Small and Medium and expensive on Tiny.** With the better of the two masks, the cost over FP16 at 30% sparsity is +2.02 pp (Tiny), +0.94 (Base), +0.29 (Small) and -0.01 (Medium), and at 50% it is +19.23, +4.19, +1.01 and +0.56. At 50% the theoretical size is 16.11, 30.11, 95.77 and 293.93 MB (4.5, 4.6, 4.8 and 5.0 times smaller than FP16) [14, 29, 33].
16. **Quantization on top of pruning costs little and can lower WER.** Adding NF4 g64 to a pruned model changes WER by -0.26 to +0.20 pp on Medium at both sparsities, by +0.10 to +0.67 pp on Small at 30% and by -0.29 pp on Small at 50% with the Wanda mask. For the SparseGPT mask at 50% it lowers WER on Base (18.89% to 16.10%) and on Small (32.52% to 10.17%), which means the joint sweep avoids the Small collapse. Tiny pays 1.58 pp at 30% and 2.43 to 4.82 pp at 50%, and Base pays 0.69 to 1.17 pp at 30% [29, 33].
17. **At 30% sparsity the joint model is not distinguishable from dense 4-bit on Small and Medium.** Joint Small gives 9.45% and Medium 8.93%, against GPTQ NF4 g64 dense at 9.64% and 9.03%, so 30% sparsity adds no measurable cost over 4-bit GPTQ at these single-run differences. On Tiny and Base the extra cost over GPTQ NF4 g64 is 1.13 and 0.49 pp [29, 33].
18. **Which mask is better in the joint sweep depends on the model.** On Tiny the Wanda mask is better (16.55% against 17.44% at 30%, 33.76% against 44.65% at 50%); on Base the SparseGPT mask is better (12.85% against 13.34%, 16.10% against 17.34%); on Small and Medium the two are within 0.45 pp and split two to two (Wanda mask lower at Small 30%, 9.45% against 9.90%, and Medium 50%, 9.50% against 9.89%; SparseGPT mask lower at Small 50% and Medium 30%) [26, 33].
19. **The joint sweep is lower than the two-step version in 13 of 16 matched pairs, and the gain is concentrated on Tiny and Base.** On Tiny it is lower by 2.45 to 9.05 pp and on Base by 0.51 to 1.44 pp (all eight pairs), while on Small and Medium every difference is within 0.32 pp with mixed sign. Eight of the 16 pairs differ by 0.5 pp or more, and all eight are on Tiny or Base [29, 33].
20. **The joint sweep beats the pipeline of the earlier weeks (Wanda, then RTN) in all 8 of 8 settings.** With the better of the two masks the cost over FP16 falls from +3.89 to +2.02 pp (Tiny 30%), +2.21 to +0.94 (Base 30%), +0.60 to +0.29 (Small 30%) and +0.43 to -0.01 (Medium 30%). At 50% the gap is 84.10 pp on Tiny (117.86% against 33.76%) and 13.91 pp on Base (30.01% against 16.10%), and 1.02 and 0.57 pp on Small and Medium [26, 29, 33].
21. **A weight update before rounding helps at 50% and not reliably at 30%.** In the two-step setting, replacing the Wanda mask alone by the Wanda mask with the SparseGPT update changes WER at 30% by +0.58 (Tiny), +0.38 (Base), -0.30 (Small) and -0.27 (Medium) pp, and at 50% by -75.05, -12.06, -1.03 and -0.35 pp. A plausible reason is that the update compensates the FP16 pruning error and RTN then adds a rounding error the update never saw, while the joint sweep accounts for both; this fits the joint gain on Tiny and Base but is not tested separately here [29, 33].
22. **Pruning first and quantizing afterwards is the better order in this setting.** With the same quantizer (RTN), the same Wanda mask rule and no weight update, quantizing first is worse than pruning first in 6 of 8 settings and within 0.04 pp in the other 2 (Small and Medium at 30%). The gap is 4.26 and 0.71 pp at 30% on Tiny and Base and 97.94, 24.67, 1.43 and 1.10 pp at 50% on Tiny, Base, Small and Medium. Quantize-first runs end with fewer zeros than prune-first runs (zero fraction 0.500 to 0.504 against 0.504 to 0.517 at 50%, and 0.302 to 0.312 against 0.316 to 0.337 at 30%), which favours them, so the gap is not explained by extra sparsity [26, 29].
23. **Quantization is cheap after pruning and pruning is expensive after quantization.** At 50% sparsity, rounding the Wanda-pruned model costs +3.74 (Tiny), +3.36 (Base), -0.82 (Small) and -0.16 (Medium) pp over the Wanda-alone run, whereas pruning the RTN-quantized model costs +101.68, +28.03, +0.61 and +0.94 pp. The cause is not isolated here; one candidate is that the importance scores computed from rounded weights are coarse (many weights are tied or already zero), which was not tested [26, 29].
24. **A better quantizer helps the quantize-first order but does not remove its penalty.** GPTQ first is below RTN first in 6 of 8 settings (by 2.00 and 65.04 pp on Tiny, 0.90 and 13.52 on Base, 0.25 and 0.25 on Medium) and above it on Small (+0.05, +0.50). It stays above the prune-first pipeline at 50% on all four checkpoints (+32.90, +11.15, +1.93 and +0.85 pp) and is below it only at 30% on Base (-0.19) and Medium (-0.27) [26, 29].
25. **The joint sweep is at or below every other ordering and variant in 7 of 8 settings.** Against the best of the five sequential variants (three prune-first, two quantize-first) the joint sweep is lower by 1.87 and 9.05 pp on Tiny, 0.51 and 1.44 pp on Base, 0.17 and 0.22 pp on Medium, 0.01 pp lower on Small at 30% and 0.01 pp higher on Small at 50% [26, 29, 33].
26. **What this supports for the pipeline.** Within the variants tested (Wanda mask, NF4 g64, RTN or GPTQ rounding, MyST calibration), pruning before quantizing is the safer order, and a joint sweep is better still. It does not cover quantize-then-prune with a weight update or other formats and sparsities [26, 29, 33].

#### Limitations of the Week 20 Evidence

- Each configuration is a single run and these runs have no confidence intervals. Differences of a few tenths of a point between single runs (for example Small GPTQ against RTN) are reported but not interpreted individually; Finding 4 rests on the consistent sign of the Base differences across budgets.
- The AWQ rows in the tables were run with the clipping search on the first 512 sampled rows; the Tiny rerun with all-clip sampling (38.47% and 20.41%) and without clipping (27.41%) is reported in Finding 3, and Base, Small and Medium were not rerun. Only the deployable scope was tested, and the published method was developed for large language models [30].
- The HAWQ-style rows use post-training quantization with RTN codes and no fine-tuning, and Small uses finite-difference traces; Medium has no HAWQ-style run.
- The joint, prune-then-RTN and quantize-then-prune runs cover two sparsities (30% and 50%) and one format (NF4 g64), each a single run; differences below about 0.3 pp are not interpreted. The reverse order was run only with the Wanda mask and no weight update, so that the quantized weights stay on the grid. The joint sweep uses the mask computed from the FP16 weights.
- All calibration used MyST training clips and all evaluation is on the MyST test set; there are no CMU Kids runs for these methods.

---


## 📊 Progress Tracker

| Week | Activity | Status |
|------|----------|--------|
| Week 1 | Literature survey: KID-Whisper, XLSR, XLS-R, MyST & CSLU datasets. GitHub repo setup. | ✅ Done |
| Week 2 | MyST corpus filtering (KID-Whisper methodology) verified against raw data across all five filter steps. | ✅ Done |
| Week 3 | Dataset composition independently re-verified via direct file scanning (`23_dataset_filtering_report.py`), cross-checked against `preprocess_myst.py`'s actual filtering/concatenation logic. Five-point consistency check confirms zero content loss or cross-session merging through concatenation. | ✅ Done |
| Week 4-6 | Vanilla (non-fine-tuned) Whisper PTQ across the full model family (Tiny.en through Large-v3, 39M-1,550M params, 10 models, ~22 methods per small model). Headline finding: quantization stability at 769M is not capacity alone but capacity × English-only training interacting - Medium.en is the only model in the study with zero collapses across every method tested. Nine findings total, including grid-shape protection limits at small scale and an outlier-severity continuum between Large-v2/v3. | ✅ Done |
| Week 7 | Self-fine-tuned tiny.en (39M) and base.en (74M) on the same `data/filtered` pipeline used throughout this study, avoiding the training-data confound of using an external, differently-filtered checkpoint. Both establish clean, monotonically-scaling FP16 baselines (14.53% and 11.91% respectively) consistent with the three externally-trained variants. | ✅ Done |
| Week 8-10 | Comprehensive PTQ for fine-tuned models across all six checkpoints (Small-EN, Medium-EN, Small-multilingual, Tiny-EN-ours, Base-EN-ours, plus SatwikDutta's externally-trained Tiny-EN for a training-recipe comparison [19]). BnB FP4 Medium-EN (8.93%) matches paper at 69.2% smaller size. K-means codebooks: k=16 collapses the four English-only checkpoints up to 244M and k=32 collapses Small-EN, while k=256 stays within 1.5 pp of FP16 on five of six checkpoints. Percentile clipping is catastrophic on Tiny-EN even at 8-bit. NF4 beats FP4 at every checkpoint below 244M; Tiny-EN-Dutta collapses under the FP4 formats (BnB FP4 58.82%, FP4 naive 287.25%) while matching Tiny-EN-ours elsewhere. | ✅ Done |
| Week 11-14 | Magnitude pruning (per-layer threshold [25]) and Wanda pruning (activation-aware importance [26]) complete across all six checkpoints (10-50%, 5% steps). Magnitude cliff onset ranges from 10-20% (Tiny-EN-Dutta) to 30-40% (Small-EN, Small-multilingual, Medium-EN), and Base-EN-ours degrades more than Tiny-EN-ours from 40%. Wanda relocates the cliff for the three larger checkpoints to 50-60% and removes the Base-EN-ours collapse (750.64% to 18.33% at 45%, a rescue of 732.31 pp). | ✅ Done |
| Week 15 | Combined Wanda pruning + quantization, 228 configurations: four English-only checkpoints x seven methods x six sparsities (168, the paper subset) plus Tiny-EN-Dutta and Small-multilingual x five methods x six sparsities (60). Interaction is checkpoint- and method-dependent: INT8 naive and BnB-INT8 never compound across the paper subset, BnB NF4 is the best 4-bit method, and BnB FP4 on Tiny-EN-Dutta compounds severely at all six sparsities. Documented: naive/pct quantization orphans Whisper's tied input/output embedding while bitsandbytes does not; operating points under a +2 pp budget (57-79% theoretical reduction) and a repetition-loop audit of the failures. | ✅ Done |
| Week 16 | Cross-corpus validation on CMU Kids [20] (licensed dataset, all 6 checkpoints): quantization, Wanda pruning (10-40%), and combined settings, 180 results in the initial batch. The training-recipe reversal replicates and sharpens into a mechanistic finding (decoder repetition-loop amplification). Parameter-count correction: Tiny-EN-ours/Dutta confirmed exactly identical (37.76M each). The INT8-compounding and FP4/NF4 findings are restated after the Week 17 audit. | ✅ Done |
| Week 17 | CMU Kids: magnitude pruning (36 results) and Wanda at 45% and 50% (12 results), 228 CMU results in total. Collapse onset is identical on both corpora for all six checkpoints; the Base-EN-ours vs Tiny-EN-ours reversal under magnitude pruning replicates and Wanda removes it on both. Outlier audit: CMU utterances average 8 words, so one looping output adds up to about 3.5 pp; raw CMU baselines are inflated (8 long outputs are 48% of Small-multilingual's 37.83%), INT8 compounding falls from 5 of 12 comparisons to 1 of 12, and the FP4/NF4 flip for Base-EN-ours becomes a tie. | ✅ Done |
| Week 18 | CMU Kids with CMU-trained checkpoints [20]: the shipped Kaldi split leaks (98.4% of test text occurs in training), so a sentence-disjoint split was built (2,893 train, 359 dev, 1,320 test utterances; 10 held-out speakers). tiny.en, base.en and small.en were fine-tuned on it (checkpoint chosen by dev loss; best epoch 0.75 for all three) and the quantization, magnitude, Wanda and combined studies were repeated: 195 compressed-model results (combined runs use seven quantizers, including BnB INT8 and naive INT4) plus 12 FP16 evaluations, with sentence-clustered paired bootstrap intervals [27, 28]. Fine-tuning improves adjusted WER by 4.1 to 8.4 pp over the untuned models, while raw WER rises because of looping outputs. 8-bit quantization is lossless at every size; BnB NF4 costs 0.83, 0.36 and 0.19 pp on Tiny, Base and Small; magnitude-pruning collapse onset matches MyST (40%, 40%, 50%) [25]; Wanda has no cliff [26]; within +2 pp the checkpoints reach 75.0% (Tiny, NF4), 76.5% (Base, NF4 + Wanda 40%) and 80.0% (Small, NF4 + Wanda 50%) theoretical reduction, and without measurable loss 51.8% (Tiny, INT8 naive + Wanda 20%), 75.0% (Base, NF4) and 77.5% (Small, NF4 + Wanda 40%), with a stored-size caveat for BnB checkpoints. A cross-corpus table sets the MyST, zero-shot-transfer and CMU-trained FP16 baselines side by side [1, 10, 20]. | ✅ Done |
| Week 19 | MyST controls: loop statistics, group-wise 4-bit and tied-embedding quantization [14, 21]. Per-utterance loop frequency and median WER for all 307 MyST results show that the Base-over-Tiny size reversal under magnitude pruning is both more frequent (81.07% against 45.34% looping utterances at 45%) and more severe (median 790.91% against 183.94%), and that Wanda reverses it [26]. Group-wise INT4, FP4 and NF4 at group sizes 32, 64 and 128 on all four checkpoints (36 runs) show that most of the naive INT4 failure is scale granularity (Tiny 611.04% per-channel against 18.37% at group 32), and that the best 4-bit setting costs 3.53, 1.01, 0.32 and 0.01 pp on Tiny, Base, Small and Medium. Quantizing the tied embedding costs 0.27 pp (Tiny) and 0.05 pp (Small) at 8 bits but breaks per-channel INT4 on Small (26.79% to 276.42%), and costs 2.04 to 4.42 pp on Tiny at group-wise 4 bits (NF4 g64: 18.06% to 20.10%). Size reductions are reported under the paper convention and with an extra FP16 embedding table (Tiny INT8 + Wanda 30%: 56.7% against 3.9%). | ✅ Done |
| Week 20 | MyST baselines for the design choices of Weeks 8 to 19: GPTQ [29], AWQ [30], HAWQ-style mixed precision [31, 32] and SparseGPT [33] on all four English-only checkpoints, 76 runs. GPTQ lowers the group-wise 4-bit cost on Tiny (NF4 g64, 3.53 to 0.89 pp) and Base (1.13 to 0.45 pp) and is not consistently different from RTN on Small and Medium; it does not rescue per-channel INT4 on Tiny and Base (47.25% and 82.72%). The AWQ implementation does not improve on RTN. Hessian-aware allocation beats perturbation-only and random allocation on Base at all three budgets and partly on Tiny, and GPTQ at 4.25 bits matches the HAWQ-style result at 6.06 bits on Tiny. SparseGPT is below Wanda in 20 of 24 settings, mainly at 40 to 50% on Tiny and Base, with one reversal (Small 50%: 32.52% against 12.01%). The mask-versus-update ablation at 30% and 50% shows the update, not the mask, rescues Wanda at 50% (Tiny 114.12% to 31.33%), and with the update fixed the Wanda mask is as good as or better than SparseGPT's; joint NF4 g64 pruning and quantization in one sweep costs +0.29 and -0.01 pp over FP16 at 30% on Small and Medium and +19.23 pp on Tiny at 50% [26, 29, 33]. Against matched prune-then-RTN controls (NF4 g64), the joint sweep has lower WER in 13 of 16 pairs, with the gain on Tiny and Base (Tiny 50%: 33.76% against 117.86% for Wanda then RTN) and differences within 0.32 pp on Small and Medium [26, 29, 33]. Quantizing first and then pruning (RTN or GPTQ, then the Wanda mask) is worse than pruning first in 6 of 8 settings and within 0.04 pp in the other two (Tiny 50%: 215.80% against 117.86%), and the joint sweep is at or below every sequential variant in 7 of 8 settings [26, 29, 33]. | ✅ Done |
| Paper | Compression Robustness of Whisper Models for Children's Speech ASR submitted to ICASSP 2027 (four English-only checkpoints; quantization, magnitude and Wanda pruning, combined compression; MyST only). | ✅ Submitted |
---

## 🔖 References

| # | Citation |
|---|---|
| [1] | Attia, A. A., Liu, J., Ai, W., Demszky, D., & Espy-Wilson, C. (2024). *KID-Whisper: Towards Bridging the Performance Gap in ASR for Children VS. Adults.* arXiv:2309.07927. |
| [2] | Fan, R., Balaji Shankar, N., & Alwan, A. (2024). *Benchmarking Children's ASR with Supervised and Self-supervised Speech Foundation Models.* Interspeech 2024. arXiv:2406.10507. |
| [3] | Conneau, A., et al. (2021). *Unsupervised Cross-lingual Representation Learning for Speech Recognition.* Interspeech 2021. arXiv:2006.13979. |
| [4] | Babu, A., et al. (2022). *XLS-R: Self-supervised Cross-lingual Speech Representation Learning at Scale.* Interspeech 2022. arXiv:2111.09296. |
| [5] | Ardila, R., et al. (2020). *Common Voice: A Massively-Multilingual Speech Corpus.* LREC 2020. |
| [6] | Pratap, V., et al. (2020). *MLS: A Large-Scale Multilingual Dataset for Speech Research.* Interspeech 2020. |
| [7] | Wang, C., et al. (2021). *VoxPopuli: A Large-scale Multilingual Speech Corpus.* ACL 2021. |
| [8] | Valk, J., & Alumae, T. (2021). *VoxLingua107: a Dataset for Spoken Language Recognition.* SLT 2021. |
| [9] | Baevski, A., Zhou, Y., Mohamed, A., & Auli, M. (2020). *wav2vec 2.0: A Framework for Self-supervised Learning of Speech Representations.* NeurIPS 2020. arXiv:2006.11477. |
| [10] | Radford, A., et al. (2023). *Robust Speech Recognition via Large-Scale Weak Supervision.* ICML 2023. arXiv:2212.04356. |
| [11] | Ward, W., Cole, R., & Pradhan, S. (2016). *My Science Tutor - Learning Science with a Conversational Virtual Tutor.* ACL 2016 System Demonstrations. |
| [12] | Shobaki, K., Hosom, J. P., & Cole, R. A. (2000). *The OGI Kids' Speech Corpus and Recognizers.* ICSLP 2000. |
| [13] | Dettmers, T., Lewis, M., Belkada, Y., & Zettlemoyer, L. (2022). *LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale.* NeurIPS 2022. arXiv:2208.07339. |
| [14] | Dettmers, T., Pagnoni, A., Holtzman, A., & Zettlemoyer, L. (2023). *QLoRA: Efficient Finetuning of Quantized LLMs.* NeurIPS 2023. arXiv:2305.14314. |
| [15] | Xiao, G., Lin, J., Seznec, M., Wu, H., Demouth, J., & Han, S. (2023). *SmoothQuant: Accurate and Efficient Post-Training Quantization for Large Language Models.* ICML 2023. arXiv:2211.10438. |
| [16] | Banner, R., Nahshan, Y., Hoffer, E., & Soudry, D. (2019). *Post Training 4-bit Quantization of Convolutional Networks for Rapid-Deployment (ACIQ).* NeurIPS 2019. arXiv:1810.05723. |
| [17] | Wu, H., et al. (2020). *Integer Quantization for Deep Learning Inference: Principles and Empirical Evaluation.* NVIDIA Technical Report. arXiv:2004.09602. |
| [18] | Nagel, M., et al. (2021). *A White Paper on Neural Network Quantization.* Qualcomm AI Research. arXiv:2106.08295. |
| [19] | Dutta, S., Chandupatla, S., & Hansen, J. H. L. (2025). *Adapting Whisper for Lightweight and Efficient Automatic Speech Recognition of Children for On-device Edge Applications.* arXiv:2507.14451. |
| [20] | Eskenazi, M., Mostow, J., & Graff, D. (1997). *The CMU Kids Corpus.* Linguistic Data Consortium, LDC97S63. |
| [21] | Barański, M., Jasiński, J., Bartolewska, J., Kacprzak, S., Witkowski, M., & Kowalczyk, K. (2025). *Investigation of Whisper ASR Hallucinations Induced by Non-Speech Audio.* ICASSP 2025. arXiv:2501.11378. |
| [22] | Ginjala, S., Fosler-Lussier, E., Myers, C. W., & Parthasarathy, S. (2026). *Do LLM Decoders Listen Fairly? Benchmarking How Language Model Priors Shape Bias in Speech Recognition.* arXiv:2604.21276. |
| [23] | Han, S., Mao, H., & Dally, W. J. (2016). *Deep Compression: Compressing Deep Neural Networks with Pruning, Trained Quantization and Huffman Coding.* ICLR 2016. |
| [24] | Williams, M., & Aletras, N. (2024). *On the Impact of Calibration Data in Post-training Quantization and Pruning.* ACL 2024. arXiv:2311.09755. |
| [25] | Han, S., Pool, J., Tran, J., & Dally, W. J. (2015). *Learning Both Weights and Connections for Efficient Neural Networks.* NeurIPS 2015. |
| [26] | Sun, M., Liu, Z., Bair, A., & Kolter, J. Z. (2024). *A Simple and Effective Pruning Approach for Large Language Models.* ICLR 2024. arXiv:2306.11695. |
| [27] | Bisani, M., & Ney, H. (2004). *Bootstrap Estimates for Confidence Intervals in ASR Performance Evaluation.* ICASSP 2004. |
| [28] | Efron, B., & Tibshirani, R. J. (1993). *An Introduction to the Bootstrap.* Chapman & Hall. |
| [29] | Frantar, E., Ashkboos, S., Hoefler, T., & Alistarh, D. (2023). *GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers.* ICLR 2023. arXiv:2210.17323. |
| [30] | Lin, J., Tang, J., Tang, H., Yang, S., Chen, W.-M., Wang, W.-C., Xiao, G., Dang, X., Gan, C., & Han, S. (2024). *AWQ: Activation-aware Weight Quantization for On-Device LLM Compression and Acceleration.* MLSys 2024. arXiv:2306.00978. |
| [31] | Dong, Z., Yao, Z., Gholami, A., Mahoney, M. W., & Keutzer, K. (2019). *HAWQ: Hessian AWare Quantization of Neural Networks with Mixed-Precision.* ICCV 2019. arXiv:1905.03696. |
| [32] | Dong, Z., Yao, Z., Arfeen, D., Gholami, A., Mahoney, M. W., & Keutzer, K. (2020). *HAWQ-V2: Hessian Aware trace-Weighted Quantization of Neural Networks.* NeurIPS 2020. arXiv:1911.03852. |
| [33] | Frantar, E., & Alistarh, D. (2023). *SparseGPT: Massive Language Models Can Be Accurately Pruned in One-Shot.* ICML 2023. arXiv:2301.00774. |
| [34] | Hutchinson, M. F. (1989). *A Stochastic Estimator of the Trace of the Influence Matrix for Laplacian Smoothing Splines.* Communications in Statistics - Simulation and Computation, 18(3), 1059-1076. |
