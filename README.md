# Sanskrit–English Audio RAG (Bhagavad Gita)

Ask a question in **English or Hindi**. The system retrieves Bhagavad Gita verses, writes a short answer that **quotes the Sanskrit in Devanagari and cites the verse**, **refuses** when the verses don't support an answer, and **reads the answer aloud** (English, Hindi and Sanskrit in one audio file).

- Design choices and evidence: [`DECISIONS.md`](DECISIONS.md)
- Evaluation and failure analysis: [`REPORT.md`](REPORT.md), full log in [`failures.md`](failures.md)
- 12 sample questions with answers and audio: [`samples/samples.md`](samples/samples.md)
- **Demo video** (question → verses → answer → audio): [bhagvad_gita_rag_tts.mp4 on Google Drive](https://drive.google.com/file/d/16NgQiUvhOEAIWsHym-sP4DVSE4Zdx94k/view?usp=drive_link)

## Pipeline

```
question (EN / HI)
  → bge-m3 embedding → cosine search over 701 verses (Sanskrit + English) → top-5 verses with references
  → refusal gate 1: top-1 score < 0.45 → refuse
  → Gemini (gemini-3.5-flash-lite, JSON, streamed): answer in the question's language,
      Sanskrit quoted inside <sa>…</sa>, citations (BG x.y), refusal gate 2: "supported": false
  → quote check: every Sanskrit quote must appear word for word in the retrieved verses
  → speech prep: split by <sa> tags, "BG 2.47" → "chapter two, verse forty-seven", all other numbers → words,
      fix a Devanagari data quirk, ~25-word chunks
  → Indic Parler-TTS on GPU (voices: Aryan for Sanskrit, Rohit for Hindi, Thoma for English) → one WAV, no truncation
      (no GPU: MMS-TTS fallback, with letters it lacks respelled: ङ, ऋ, ॐ, ऽ)
```

## Run it

**Quick demo (Colab T4 GPU, ~30 min; on CPU it falls back to MMS-TTS):**
1. Put this repo's `data/` folder in Google Drive as `MyDrive/immverse_ai/data/` (the demo reads `verses.jsonl`, `doc_emb.npy`, `index_config.json`, `threshold.json` from there).
2. Open `notebooks/demo.ipynb` in Google Colab in a **fresh runtime** and choose Runtime → Change runtime type → **T4 GPU**. The first cell installs parler-tts with `transformers==4.46.1` and `sentence-transformers==5.1.2`; if `transformers` was already imported in the session, restart it first.
3. Add Colab secrets (key icon, turn on notebook access): `GEMINI_API_KEY` (free key from Google AI Studio) and `HF_TOKEN` (Hugging Face read token).
4. **Runtime → Run all.** Section 5 answers one question with verses, streamed answer and audio; section 6 regenerates the audio for the 12 saved sample answers (no Gemini calls; set `REGENERATE_ANSWERS = True` to ask Gemini again); section 7 prints timings, and peak GPU memory when run on a GPU.

**Full reproduction (in order):**

| Notebook | What it does | Runtime |
|---|---|---|
| `notebooks/audio_rag_model_selection.ipynb` | Data cleaning, 40-question eval set, embedding comparison, index, refusal threshold, Gemini vs Qwen3-8B (4-bit) | T4 GPU (embeddings, Qwen) |
| `notebooks/speech_tts_colab.ipynb` | TTS comparison: MMS-TTS vs Indic Parler-TTS, blind rating sheet | CPU or GPU (Parler is ~30× slower than real time on CPU) |
| `notebooks/demo.ipynb` | End-to-end question → audio, 12 samples, performance | T4 GPU with Indic Parler-TTS (saved run: peak 7.90 GB); CPU falls back to MMS-TTS |

The notebooks share files through Google Drive (`MyDrive/immverse_ai/`); each saves what the next one needs. For full reproduction copy `data/`, `eval/` and `results/` there: the manual scores (`results/answers_*_scored.csv`) are read, not recomputed. Indic Parler-TTS is a gated model: accept its terms at huggingface.co/ai4bharat/indic-parler-tts before running the speech notebook. If Colab errors with `cannot import name 'runtime_version' from 'google.protobuf'`, run the install cell first in a fresh session (it removes TensorFlow and upgrades protobuf after parler-tts).

## Repository

```
notebooks/   the three notebooks above (with outputs)
data/        verses.jsonl (701 cleaned verses), doc_emb.npy (bge-m3 vectors), index_config.json,
             threshold.json, raw/ (original gita/gita files + LICENSE)
eval/        questions.jsonl — 40 hand-labelled questions (31 EN, 9 HI; 7 unanswerable)
results/     embedding comparison, retrieval misses, threshold sweep, answers from both LLMs with
             automatic and manual scores, tts_bakeoff/ (timings, ratings)
samples/     12 demo questions: WAV files, samples.md, samples.json, performance.csv,
             rating_sheet.csv (listener ratings, 1–5)
DECISIONS.md, REPORT.md, failures.md
```

## Data and licenses

- **Corpus:** [gita/gita](https://github.com/gita/gita) (Unlicense), 701 verses: Sanskrit (Devanagari), transliteration, English translation by **Swami Sivananda** as included in the dataset. The Sanskrit text is ancient and public domain; the translation's original copyright status was not independently verified, so it is used here for non-commercial educational evaluation only.
- **Models:** BAAI/bge-m3 (MIT) · Gemini API (hosted, allowed by the assignment) · Qwen3-8B (evaluated only) · ai4bharat/indic-parler-tts (Apache-2.0, used in the demo) · facebook/mms-tts-hin and mms-tts-eng (CC-BY-NC-4.0, non-commercial; CPU fallback only).

## Known limitations

- Retrieval misses questions whose wording differs from the translation ("avatar", "surrender", "moderation in food").
- Indic Parler-TTS needs a GPU: on a T4 it takes about 2× the audio length (73 s for a 36 s answer). Without a GPU the demo falls back to MMS-TTS, whose CC-BY-NC-4.0 licence is non-commercial (not open-source in the strict sense), and which reads Sanskrit with its Hindi voice.
- Speech ratings come from one listener (me), not blind: 20 Parler samples (mean 4.75) and 10 MMS samples (4.4). Parler's English voice mispronounces some words and sounds flatter than its Sanskrit and Hindi voices.
- Demo retrieval and generation timings are from an earlier CPU run; the final audio was regenerated with Parler on a T4 (peak GPU memory 7.90 GB).
