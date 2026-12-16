# Design decisions — Sanskrit–English Audio RAG

Each entry: what I chose, why, what else I considered, and what would make me change it.

## 1. Demo and compute
- **Choice:** One Google Colab notebook (T4 GPU, 15 GB). Gradio UI optional.
- **Why:** The assignment asks for "one notebook or small app"; no hosting required. My laptop has no NVIDIA GPU.
- **Setup:** All data/results saved to Google Drive so a Colab disconnect loses nothing. API keys stored as Colab Secrets, never in code.

## 2. Corpus: gita/gita (GitHub)
- **Choice:** `gita/gita` dataset, 701 verses (Devanagari, transliteration, 5 English + 2 Hindi translations).
- **Why:**
  - License: repo is under the **Unlicense** (most permissive).
  - Clean Unicode Devanagari (PDF extraction often breaks vowel signs and conjuncts).
  - Structured JSON with verse-level fields joined by `verse_id` — needed for verse citations.
  - Powers a live app (bhagavadgita.io); 182 stars / 116 forks.
- **Alternatives:** Gita PDF (broken Devanagari extraction, manual verse parsing, usually copyrighted); vedicscriptures (many commentaries, translation licenses unclear); **DharmicData (ODbL, clear license) = backup**; Kaggle/HF datasets (licenses vary; one HF dataset had missing matras).
- **Caveat:** The repo license covers the repo; translations are by other authors and their original copyright status was not verified. Used for non-commercial educational evaluation.
- **701 vs 700:** some editions count an extra verse at the start of chapter 13, so I avoided chapter 13 in eval questions.

## 3. English translation: Swami Sivananda
- **Compared 5 English translators** (all 701 verses complete) on: very short entries, junk (HTML/symbols), readability (verses 2.47, 3.19).
- **Result:** Sivananda 0 short / 0 junk, simple modern English using the words users type ("attachment", "results", "work"). Backup: Adidevananda.
- **Rejected:** Purohit Swami (2 very short entries); Sankaranarayan (archaic style, weaker query match and harder for TTS).

## 4. No Hindi translation in the index
- **Why:** The task requires Hindi *questions*, not a Hindi corpus. A multilingual embedder handles cross-lingual retrieval; the LLM answers in the question's language. Simpler data, one less license question.
- **Risk:** weaker Hindi retrieval → Hindi scores reported separately.
- **Not tested.** Would change if Hindi retrieval is clearly worse (next experiment: add Tejomayananda Hindi).

## 5. Cleaning
- Unicode NFC normalization.
- Removed verse-number labels (`।।2.47।।`) from Sanskrit and leading "2.47" from English (else TTS reads them, LLM may quote them).
- Fixed words glued together after collapsing line breaks: space after danda, and after "उवाच" — matching both the independent vowel उ and the vowel sign ु (sandhi form, e.g. भगवानुवाच).
- Validated with a script over all 701 verses: 0 missing translations, 0 glued words.

## 6. Chunking: one verse per chunk
- **Why:** citations are verse-level (BG 2.47); verses are short (~26 words) and self-contained.
- **Trade-off:** ideas spanning two verses (e.g. 2.62–2.63) get split → handled by allowing multiple gold verses.
- **Not tested:** other chunk sizes. Alternative / next step: windows of 2–3 consecutive verses.

## 7. Evaluation set (frozen before any model run)
- 40 questions: 31 EN, 9 HI; 33 answerable, 7 unanswerable.
- Unanswerable in 3 types: off-topic (cricket, recipe), same-epic but not in the Gita (Ravana, Draupadi), about the Gita but not in its text (when written, first translator).
- Several Hindi questions target the same verses as English ones, to isolate the language effect.
- Gold labels verified by printing every question next to its gold verse text; all verses that directly answer a question are included (e.g. Q25: 2.40 + 6.40; Q29: 2.38 + 2.48).

## 8. Embeddings: bge-m3, embedding Sanskrit + English
- **Shortlist from public benchmarks** (MTEB/MMTEB leaderboard, Hindi-BEIR): bge-m3, multilingual-e5-large-instruct, Qwen3-Embedding-0.6B.
- **Tested on my eval set (33 answerable):**

| Model | Text | R@5 all | MRR all | R@5 EN | R@5 HI | MRR HI |
|---|---|---|---|---|---|---|
| **bge-m3** | **sa+en** | **0.879** | **0.614** | **0.88** | **0.875** | 0.478 |
| Qwen3-Emb-0.6B | sa+en | 0.727 | 0.614 | 0.76 | 0.625 | 0.582 |
| mE5-large-instruct | sa+en | 0.727 | 0.583 | 0.72 | 0.75 | 0.553 |
| bge-m3 | sa_only | 0.485 | 0.347 | 0.44 | 0.625 | 0.497 |
| mE5-large-instruct | sa_only | 0.394 | 0.373 | 0.32 | 0.625 | 0.533 |
| Qwen3-Emb-0.6B | sa_only | 0.364 | 0.214 | 0.32 | 0.50 | 0.408 |

- **Finding 1:** adding the English translation raised bge-m3 Recall@5 from 0.49 to 0.88 — queries are EN/HI, not Sanskrit.
- **Finding 2:** with Sanskrit only, Hindi beats English (0.625 vs 0.44) — shared Devanagari script/vocabulary.
- **Why bge-m3:** highest Recall@5 (the LLM sees the top 5), tied best MRR, MIT license, fits a T4 easily, 8192-token context, can also produce sparse vectors if hybrid is ever needed.
- **Weakness:** lowest Hindi MRR (finds Hindi matches but ranks them 2nd–4th) → reranker is a candidate.
- **Caveat:** only 8 answerable Hindi questions (one question = 12.5 points).
- Decided after the comparison (shortlist → test → decide).

## 9. Retrieval: dense only, NumPy cosine
- 701 vectors → no vector DB needed. ~23 ms per query on T4.
- Top-5 results cached for all eval questions so both LLM backends get identical context.
- **BM25/hybrid not tested** (a judgement from the misses, not an experiment): 3 of 4 real misses are vocabulary mismatches where the query word is absent from the verse (avatar vs "manifest", surrender vs "refuge"), so keyword search would not help. Better candidates: query rewriting, reranking top-20 (gold ranks were 15–23).

## 10. Refusal threshold: 0.45 (top-1 cosine, bge-m3)
- Answerable top-1 scores: 0.51–0.73. Unanswerable: 0.34–0.52.
- At 0.45: 0% answerable wrongly refused, 4/7 unanswerable refused before generation; 3 hardest (Draupadi, "when written", Hindi Ravana) go to the LLM.
- **Why lower than 0.50:** two gates. A wrong refusal at the retrieval gate can't be recovered; a wrongly passed question can still be refused by the LLM (`supported: false`).
- **Not done:** per-language thresholds (Hindi scores run ~0.03 higher) — would overfit with one Hindi unanswerable question.
- **Caveat:** tuned on only 7 unanswerable questions.

## 11. Answer generation
- **Prompt:** answer only from the given verses, in the question's language, 3–6 sentences, quote Sanskrit exactly in Devanagari wrapped in `<sa>…</sa>`, cite as (BG x.y), return JSON `{supported, answer, cited_verses}`; temperature 0.
- **Why `<sa>` tags:** Hindi and Sanskrit share Devanagari, so TTS can't tell them apart by script; tags tell it where to switch to the Sanskrit voice.
- **Backends:** hosted LLM (required path) + self-hosted Qwen3-8B 4-bit (bonus), compared on the same 40 questions and cached contexts.
- **Hosted model:** gemini-3.5-flash-lite (free tier). gemini-3.8-flash was the first choice but returned repeated 503 "high demand" errors (~6 min per question).
- **Retries:** only on transient errors (429, 500, 503); configuration errors (400) fail immediately.
- **New metric:** quote exactness — every `<sa>` quote must appear verbatim in the cited verses' Sanskrit. The demo runs the same check on every answer (against the retrieved verses) and writes the result to `samples.md`.

### Gemini results so far (40 questions)
- **Unanswerable: 7/7 refused.** 4 by the retrieval gate (cricket, Ravana EN, paneer, first translator); 3 by the LLM gate (Draupadi, "when written", Ravana HI) → the two-gate design and the 0.45 threshold worked as intended.
- **Answerable: 30/33 answered.** The 3 refusals are exactly the 3 real retrieval misses (Q11, Q21, Q28).
- **Automatic checks (Gemini):**

| Metric | Result |
|---|---|
| Refusal decision correct | 37/40 (the 3 errors = retrieval misses) |
| Answerable answered | 30/33 |
| Unanswerable refused | 7/7 |
| Citations only from retrieved verses (no invented refs) | 30/30 |
| Answers containing a Sanskrit quote | 30/30 (after case-insensitive tag parsing; see failures #19) |
| Quotes exact (verbatim in the cited verse) | 30/30 |
| Cites at least one gold verse | 29/30 (Q1: valid answer, incomplete gold label) |

- Run time ~15 min for 40 questions including 503 retries and a 13 s delay for the free-tier rate limit.

### LLM comparison: Gemini vs self-hosted Qwen3-8B (4-bit), same 40 questions and cached contexts

| Metric | gemini-3.5-flash-lite | Qwen3-8B 4-bit (T4) |
|---|---|---|
| Refusal decision correct | 37/40 | 37/40 |
| Unanswerable refused | 7/7 | 7/7 |
| Answer in the question's language | 40/40 | 34/40 |
| Hindi question → Hindi answer | 9/9 | 3/9 |
| Citations only from retrieved verses | 30/30 | 30/30 after normalizing "BG x.y" (raw: 20/30; Qwen ignored the citation format) |
| Answers with a `<sa>` Sanskrit quote | 30/30 | 0/30 |
| Quotes exact | 30/30 | — |
| Peak GPU memory | 0 (hosted) | 6.94 GB |
| Avg generation time | not reliable yet* | 9.2 s |

\*Gemini timing included the 13 s rate-limit sleep and 503 retries (timer bug in `run_backend`); to be re-measured per question in the demo.

**Manual scores (LLM-drafted against the verse text, then every row reviewed by me; I agreed with all scores):**

| Manual metric | Gemini | Qwen3-8B 4-bit |
|---|---|---|
| Faithful (every claim supported by the verses) | 40/40 | 36/40 (Q11, Q27, Q28, Q37) |
| Citation accurate (cited verse supports its sentence) | 40/40 | 37/40 (Q11, Q13, Q27) |
| Refusal decision correct | 37/40 | 37/40 (both: Q11, Q21, Q28 = retrieval misses) |

Scoring rules: faithful = 0 if any claim is not in the verses, including false claims made inside a refusal; citation = 0 if a cited verse doesn't support the sentence it's attached to; language and helpfulness problems are tracked separately, not as faithfulness. Files: `results/answers_*_scored.csv` (answer, cited verse text side by side, score and reason per row).

- **Decision: Gemini is the main backend.** Both refuse equally well, but Qwen never produced the required `<sa>` Sanskrit quotes, answered 6 of 9 Hindi questions in English (the assignment requires the question's language), ignored the required citation format, and misapplied a retrieved verse in one Hindi answer (Q27). Qwen is kept as the self-hosted bonus backend, with these weaknesses documented.
- **Would change if:** a prompt fix (few-shot example, explicit language rule) made Qwen reliable — it is free, has no rate limits or 503s, and fits in 7 GB.

## 12. Speech (TTS) — plan and set-up
- **Candidates:** Indic Parler-TTS (AI4Bharat, 0.9B; Sanskrit officially supported, one Sanskrit voice "Aryan") vs Indic-Speak (Bodhan AI / AI4Bharat, 3.78B Llama-3.2-3B based; Sanskrit is a *Preview*-tier language with voices Aryaman/Bharati; Hindi and English are *Production*-tier and share speakers such as Amit). The Parler model card itself recommends Indic-Speak as higher quality.
- **Licenses:** Parler — Apache 2.0 (confirmed on the Hugging Face model card); it is a gated model, so access has to be accepted on the model page before the HF token can download it. Indic-Speak — Indic Open Model License v1.0: free with conditions (attribution, same license downstream, sign-off before hosting as an API).
- **Separate sessions:** Indic-Speak needs `transformers>=5`; parler-tts installs an older version, so each engine runs in its own Colab session.
- **Fair comparison:** same 10 real Gemini answers, same text preparation and 25-word chunking, **male voices for both** (Parler: Aryan/Rohit/Thoma; Indic-Speak: Aryaman/Amit/Amit) so there's no gender switch at Sanskrit boundaries.
- **Test set:** EN, HI, a long 3-verse answer (Q6), quotes inside parentheses (Q14), the broken-matra verse 3.25 (Q1), the Hindi answer with English words (Q31), and refusals in both languages (Q34, Q40). 10 answers × 2 engines = 20 samples for listener ratings.
- **Text preparation:** split on `<sa>` tags (case-insensitive), expand "BG 2.47" → "chapter two, verse forty-seven" (English in every answer, including Hindi — see failures #28), repair halant + ि, normalize punctuation, keep apostrophes (one's), chunk at sentence/danda boundaries (max ~25 words) and join chunks with 0.3 s pauses so long answers are never truncated.
- **Blind rating:** samples are renamed randomly so raters don't know the engine; the key is kept separately.
- **Change of plan (no GPU before the deadline):** the free Colab GPU quota ran out and Kaggle phone verification was still pending, so Indic-Speak (needs a GPU and `transformers>=5`) was replaced by **Meta MMS-TTS** (`facebook/mms-tts-hin`, `facebook/mms-tts-eng`; 36M parameters each, CC-BY-NC-4.0), which runs in seconds on CPU. There is no MMS Sanskrit model, so Sanskrit is read by the Hindi model; inside Hindi text, Latin-script words (verse references, stray English) are routed to the English model. Indic-Speak is listed as future work.
- Notebook: `notebooks/speech_tts_colab.ipynb` (Run all; GPU or CPU). An earlier GPU-only draft (Parler + Indic-Speak) produced no results used here and is not included.

### Speech results (CPU, Colab free tier without GPU)

| Engine | Samples | Speed (real-time factor, CPU) | Avg synth time | Rating, all samples | Rating, same 5 answers |
|---|---|---|---|---|---|
| Indic Parler-TTS | 5 | **30.6×** slower than real time | 603 s per answer | **4.8** | **4.8** |
| MMS-TTS (hin + eng) | 10 | **1.2×** (about real time) | 32 s per answer | 4.4 | 4.4 |

Same-answer comparison (Q2, Q26, Q31, Q34, Q40): Parler rated higher on every answer containing Sanskrit or mixed language (Q2, Q26, Q31: 5 vs 4); MMS rated higher on the Hindi refusal (Q40: 5 vs 4, Parler glitched/swallowed words). Lowest score: MMS on Q27 (Hindi + Sanskrit), 3/5. No answer was truncated (longest 45 s, 9 chunks).

Mispronunciations / issues noted by the listener: MMS — "और" and "eternal" unclear in the Hindi answer with English words (Q31); abrupt cut at the Sanskrit↔English switch (Q1); US-accented English (Q14). Parler — words swallowed in the Hindi refusal sentence (Q40). Parler's Sanskrit was described as "very smooth, not robotic".

**Missed by the listening test, found in review and fixed in the demo:** MMS skipped Sanskrit ङ, ऋ and ऽ (its Hindi vocabulary has no symbol for them; 258 of 701 verses contain one), and plain numbers lost digits ("18 chapters and 700 verses" → "1 chapters and 00 verses"). The MMS ratings above were made before the fix. See failures #41–42.

- **First decision: MMS in the demo**, because Parler needs ~10 minutes per answer on CPU (30× real time) and no GPU was available.
- **Final decision (after review): Indic Parler-TTS in the demo on GPU, MMS only as the CPU fallback.** Review pointed out that MMS's CC-BY-NC-4.0 licence is non-commercial, so it may not count as the "open-source" TTS the brief requires; Parler is Apache-2.0 and rated higher. With a T4 available again, Parler runs at about 2× real time (72.9 s for 36.2 s of audio on average), which is acceptable for the demo.
- **Install note:** parler-tts pins `transformers==4.46.1`, and sentence-transformers 6 needs `transformers>=5`, so the demo pins `sentence-transformers==5.1.2` (failures #43).
- **Caveats:** ratings are from **one listener** (me), who had already seen the file names, so they are not fully blind; Parler has only 5 samples here because of CPU time. Next step: 3+ independent raters on the blind folder.
- **Final demo ratings (Parler on T4, 15 files: the 12 samples + 3 video answers):** mean **4.73** (11 rated 5, 4 rated 4); with the 5 comparison samples, **20 Parler ratings, mean 4.75**. Mispronounced: English "longing", "limbs", "regard", "exceedingly", "one's own nature"; Hindi "आनंदित". None in the Sanskrit quotes. The English voice sounds flatter than the Sanskrit one. File: `samples/rating_sheet.csv`. Same caveat: one listener, not blind.
- Files: `results/tts_bakeoff/` (`*_runs.csv` timings, `ratings_with_engine.csv`, `tts_summary.csv`).

## 13. End-to-end demo (12 sample questions; Colab free tier)

Question 1 is the assignment's example question and is almost the same as eval question 1; the other 11 are worded differently from the eval questions, though some cover the same topics.

| Stage | Mean | Median | Max |
|---|---|---|---|
| Retrieval (bge-m3 on CPU, first run) | 0.47 s | 0.39 s | 1.03 s |
| Generation (gemini-3.5-flash-lite) | 14.3 s | 5.3 s | 69.5 s (three 503 retries) |
| Speech (MMS on CPU, first run) | 25.1 s | 26.5 s | 42.5 s |
| Speech (MMS on T4 GPU) | 1.46 s | 1.76 s | 2.19 s |
| **Speech (Indic Parler-TTS on T4 GPU, final run)** | **72.9 s** | 78.0 s | 123.1 s |
| Audio length (final run) | 36.2 s | 38.4 s | 61.5 s |

- Generation is ~1 s when Gemini isn't overloaded; the mean is inflated by free-tier 503 retries (Q5, Q9, Q10).
- Final run: after the speech fixes, the same 12 answers were re-used (no new Gemini calls) and only the audio was regenerated with Indic Parler-TTS on a T4 GPU.
- **Peak GPU memory (T4, Parler): 7.90 GB** (bge-m3 + Indic Parler-TTS); with MMS it was 2.73 GB. For comparison, Qwen3-8B 4-bit needed 6.94 GB.
- Quote check: 21 of 22 quotes are word for word; sample 1 has the 18.9 misquote (failures #37).
- Results: 8 answered, 4 refused. Both out-of-scope questions (Ramayana author, cricket in Hindi) were refused. 2 answerable questions were refused (anger control, moderation in food and sleep) — see failures #35–36.
- Files: `samples/sample_01–12.wav`, `samples/samples.md` (question, retrieved verses, answer, citations, quote check), `samples/samples.json`, `samples/performance.csv`.

## Not done (time / compute)
- Indic-Speak TTS (needs a GPU; quota ran out)
- Self-hosted LLM in the final demo (Qwen evaluated, not used — see §11)
- TTS fine-tuning for Sanskrit
