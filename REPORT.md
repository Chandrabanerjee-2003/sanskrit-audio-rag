# Report: Sanskrit–English Audio RAG

Demo video: [bhagvad_gita_rag_tts.mp4](https://drive.google.com/file/d/16NgQiUvhOEAIWsHym-sP4DVSE4Zdx94k/view?usp=drive_link) · Repository guide: `README.md`

A Bhagavad Gita question-answering system: English or Hindi question → retrieved verses → grounded answer that quotes the Sanskrit and cites the verse (or refuses) → audio. Built and evaluated on Google Colab's free tier. The main choices were compared against alternatives on my own data: English translation, text embedded per verse, embedding model, refusal threshold, LLM and TTS engine. Chunk size, BM25 and a Hindi-translation index were **not** tested; for those I give the reasoning instead. Details are in `DECISIONS.md`.

## 1. Design choices

| Stage | Choice | Why (evidence) |
|---|---|---|
| Corpus | gita/gita, 701 verses, Swami Sivananda English | Unlicense, clean Unicode Devanagari, verse-level fields. Compared 5 English translators on completeness, junk and readability; Sivananda was clean and uses everyday wording. A PDF was rejected: Devanagari extraction drops vowel signs and verse boundaries must be parsed by hand. |
| Cleaning | NFC, verse numbers removed, glued words split | A validation script over all 701 verses found words glued after line breaks, including the sandhi form "ुवाच" that a naive "उवाच" rule misses. |
| Chunking | One verse per chunk, Sanskrit + English | Citations are verse-level and verses are short (~26 words). Adding the English translation raised Recall@5 from 0.49 to 0.88. Other chunk sizes (e.g. 2–3 verse windows) were not tested; the misses I examined came from vocabulary mismatch, not split context. |
| Hindi | No Hindi translation indexed (not tested) | The task needs Hindi *questions*; a multilingual embedder retrieves across languages and the LLM answers in Hindi. Hindi scores are reported separately. |
| Embeddings | BAAI/bge-m3 (dense, cosine, NumPy) | Best of 3 models on my eval set (below). 701 vectors need no vector DB (~0.4 s on CPU). BM25 not tested: the key words of the missed queries don't appear in the verses, so keyword search is unlikely to help. |
| Refusal | Two gates: top-1 score < 0.45, then LLM `supported: false` | Answerable top-1 scores 0.51–0.73, unanswerable 0.34–0.52. Set below the best-fit 0.50 because a wrongly passed question can still be refused by the LLM, but a wrongly blocked one can't be recovered. |
| Generation | gemini-3.5-flash-lite, temperature 0, JSON, streamed; every Sanskrit quote checked word for word against the retrieved verses | Beat self-hosted Qwen3-8B 4-bit (below). Sanskrit quotes are wrapped in `<sa>…</sa>` because Hindi and Sanskrit share a script, so the speech step can't tell them apart otherwise. |
| Speech | **Indic Parler-TTS** (Apache-2.0) in the demo on GPU, voices Aryan (Sanskrit), Rohit (Hindi), Thoma (English); MMS-TTS only as the CPU fallback | Parler rated higher (4.8 vs 4.4, below) and is Apache-2.0, so it meets the "open-source TTS" rule without argument. On a T4 it runs at about 2× real time; on CPU it is 30× slower, so without a GPU the demo falls back to MMS (CC-BY-NC-4.0, non-commercial). The demo first used MMS; it was switched to Parler after review flagged MMS's licence. |

## 2. Evaluation

**Eval set:** 40 questions I wrote and labelled (31 English, 9 Hindi; 33 answerable, 7 unanswerable of three kinds: off-topic, same epic but not in the Gita, and about the Gita but not in its text). Gold verses were checked by reading each verse and frozen before any model ran.

### Retrieval (33 answerable questions)

| Model | Text embedded | Recall@5 | MRR | R@5 EN | R@5 HI |
|---|---|---|---|---|---|
| **bge-m3** | **Sanskrit + English** | **0.879** | **0.614** | **0.88** | **0.875** |
| Qwen3-Embedding-0.6B | Sanskrit + English | 0.727 | 0.614 | 0.76 | 0.625 |
| multilingual-e5-large-instruct | Sanskrit + English | 0.727 | 0.583 | 0.72 | 0.75 |
| bge-m3 | Sanskrit only | 0.485 | 0.347 | 0.44 | 0.625 |

4 misses: one is a labelling gap (the retrieved verses also answer it; reviewed Recall@5 = 0.909), three are vocabulary mismatches. Caveat: only 8 answerable Hindi questions.

### Answers (40 questions, same retrieved verses for both LLMs)

| | Gemini 3.5 Flash-Lite | Qwen3-8B 4-bit (self-hosted, T4) |
|---|---|---|
| Faithful (manual) | **40/40** | 36/40 |
| Citation accurate (manual) | **40/40** | 37/40 |
| Refusal decision correct | 37/40 | 37/40 |
| Unanswerable refused | 7/7 | 7/7 |
| Hindi question → Hindi answer | **9/9** | 3/9 |
| Answers with a Sanskrit quote | **30/30** | 0/30 |
| Quotes verbatim (automatic check) | 30/30 | — |
| Peak GPU memory | hosted | 6.94 GB |

All 3 wrong refusals in both models are the 3 retrieval misses: the models refused rather than answering from memory. Manual scores were drafted with an LLM against the verse text and every row reviewed by me.

### Speech (one listener, 1–5)

| Engine | Samples rated | Mean rating | Speed |
|---|---|---|---|
| **Indic Parler-TTS, final demo** (12 samples + 3 video answers, T4) | 15 | **4.73** (11 × 5, 4 × 4) | ~2× real time on T4 |
| Indic Parler-TTS, TTS comparison (CPU) | 5 | 4.8 | 30.6× real time on CPU |
| **Indic Parler-TTS, all** | **20** | **4.75** | |
| MMS-TTS, TTS comparison (CPU, before the text-preparation fixes) | 10 | 4.4 | 1.2× real time on CPU |

On the 5 answers rated with both engines, Parler scored higher on every answer with Sanskrit or mixed language; MMS scored higher on one Hindi refusal where Parler dropped words. No answer was truncated (longest 67 s). Ratings: `samples/rating_sheet.csv` (demo) and `results/tts_bakeoff/ratings_with_engine.csv` (comparison).

**Mispronunciations, final demo (Parler):** English "longing", "limbs" (sample 4), "regard", "exceedingly" (sample 5), "one's own nature" (sample 6); Hindi "आनंदित" (sample 8). None of the flagged words were in the Sanskrit quotes. Other notes: the English voice sounds flat next to the Sanskrit voice (sample 6); a voice that is not very deep (sample 3); natural modulation and pauses at commas in Hindi (sample 10).
**Mispronunciations, comparison:** "और" and "eternal" unclear in a Hindi answer with English words (MMS); abrupt cut at Sanskrit↔English switches (MMS); US-accented English (MMS); words swallowed in a Hindi sentence (Parler).

Caveats: one listener (me), not blind, since I knew which engine made each file; no second listener was available before the deadline.

Two text-preparation bugs were found after the ratings and fixed in the demo: the MMS voices silently skip characters missing from their vocabulary, so Sanskrit ङ, ऋ and ऽ were dropped (the earlier MMS versions of demo samples 1, 3, 4: सङ्गं, अहङ्कारं, कूर्मोऽङ्गानीव), and plain numbers lost digits ("18 chapters and 700 verses" → "1 chapters and 00 verses"). The MMS ratings above were made before the fix.

### Performance (demo, 12 sample questions)

| Stage | Device | Mean | Median | Max |
|---|---|---|---|---|
| Retrieval (bge-m3) | CPU | 0.47 s | 0.39 s | 1.03 s |
| Generation (Gemini, hosted) | — | 14.3 s | 5.3 s | 69.5 s |
| Speech (Indic Parler-TTS), final run | T4 GPU | **72.9 s** | 78.0 s | 123.1 s |
| Speech (MMS), earlier run | T4 GPU | 1.46 s | 1.76 s | 2.19 s |
| Speech (MMS), first run | CPU | 25.1 s | 26.5 s | 42.5 s |

**Peak GPU memory (demo, T4, Parler): 7.90 GB** (bge-m3 + Indic Parler-TTS); with MMS it was 2.73 GB. Parler took 72.9 s on average for 36.2 s of audio, about 2× real time. Retrieval and generation times come from the first run on CPU: later runs re-used those answers and only regenerated the audio, on a T4. Generation is about 1 s without contention; the mean is inflated by free-tier 503 retries on 3 of 12 calls. For comparison, self-hosted Qwen3-8B 4-bit needed 6.94 GB.

## 3. Failure analysis (selected; 45 numbered entries in `failures.md`)

| # | What happened | Traced to | Evidence / fix |
|---|---|---|---|
| 1 | "Why does Krishna take birth again and again?" retrieved verses about rebirth of beings; gold 4.7–4.8 at rank 16; the LLM refused | Retrieval | The translation says "I manifest Myself", not avatar/birth. Same verses missed in Hindi too, so the cause is the verse wording, not the query language. Fix: query rewriting or a reranker over the top 20. |
| 2 | "What does Krishna say about moderation in food and sleep?" refused | Retrieval | 6.16–6.17 not retrieved; the eval phrasing "eats or sleeps too much" did hit them. Vocabulary mismatch. |
| 3 | "Draupadi's five husbands" passed the score gate (0.48) | Retrieval → caught by generation | Verse 1.18 literally names "sons of Draupadi". The LLM refused correctly, which is why two gates are used. |
| 4 | Qwen answered 6 of 9 Hindi questions in English and never used `<sa>` quotes | Generation | Same prompt and context as Gemini (9/9, 30/30). Disqualifying for this task. |
| 5 | Qwen, Q11: refused but stated "Krishna does not take birth again and again (BG 2.21)" | Generation | A false claim inside a refusal, with a citation about the Self, not Krishna. Refusals must stay scoped to "the provided verses". |
| 6 | Gemini quoted "कार्यामित्येव" for "कार्यमित्येव" (18.9) | Generation | The only non-verbatim quote in 52 answers; flagged by the quote check, which runs in the eval and in the demo (`samples.md`, sample 1). |
| 7 | Quote looked corrupted ("निश्िचतं") | Data | Gemini copied the source exactly: 25 of 701 verses store ि before the consonant (legacy font conversion). Fixed in speech preprocessing only, so the evaluation stays frozen. |
| 8 | Gemini closed a quote with `</Sa>` | Generation → speech | The segmenter would have read Sanskrit in the English voice. Tags are now parsed case-insensitively. |
| 9 | "और" and "eternal" unclear; abrupt cuts at Sanskrit↔English switches (MMS) | Speech (starts in generation) | English words inside Hindi answers are routed word by word to a different model, so prosody breaks. Fix: forbid English words in Hindi answers; a single multilingual voice. |
| 10 | Parler needed ~10 minutes per answer | Speech / compute | 30× real time on CPU; unusable without a GPU. On a T4 it runs at about 2× real time, so the final demo uses it there. |
| 11 | Sanskrit letters skipped: सङ्गं read as "स्गं" (samples 1, 3, 4) | Speech | The Hindi MMS vocabulary has no ङ, ऋ, ॐ or ऽ and its tokenizer drops unknown characters without an error; 258 of 701 verses contain one. Fixed by respelling (ङ् → ं, ऋ → रि, ॐ → ओम्, ऽ removed) and a check that warns if any character would be dropped. |
| 12 | "18 chapters and 700 verses" read as "1 chapters and 00 verses" | Speech | Only verse references were turned into words; the voices know only some digits. Fixed: every number becomes words (English via num2words, Hindi via a number table), including verse ranges. |
| 13 | English words mispronounced by Parler ("limbs", "regard", "exceedingly") and a flat English voice | Speech | Indic Parler's English voice (Thoma) is weaker than its Sanskrit and Hindi voices. Fix: try other English speaker descriptions, or a separate Apache-2.0 English TTS for English segments. |

## 4. Simplifying assumptions

- Verse references are read in English in every answer ("chapter two, verse forty-seven"), including Hindi ones.
- One global refusal threshold, although Hindi queries score ~0.03 higher (one Hindi unanswerable question is too few to calibrate separately).
- Free-tier compute only: Colab's GPU quota ran out mid-project, so the TTS comparison and the first demo run were on CPU, and Indic-Speak (needs a GPU and `transformers>=5`) was replaced by MMS. The final demo audio was regenerated with Indic Parler-TTS on a T4.

## 5. Next steps

1. **Retrieval:** query rewriting into the translation's vocabulary, a reranker (bge-reranker-v2-m3) over the top 20 (missed gold verses sat at ranks 15–23), and small-to-big context (give the LLM each hit's neighbouring verses).
2. **Generation:** define partial support so "How can I control my anger?" isn't flagged as unsupported while still answering; forbid English words in Hindi answers.
3. **Speech:** faster Parler (half precision, batching chunks) so answers play sooner; try Indic-Speak (needs `transformers>=5`); cross-fades at language switches; more independent, fully blind raters.
4. **Evaluation:** more Hindi questions (8 answerable is small) and per-language thresholds.
5. **Bonus items not done:** TTS fine-tuning for Sanskrit; the self-hosted LLM in the final demo (Qwen was evaluated but not used).
