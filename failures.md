# Failure log — Sanskrit–English Audio RAG

Each entry is traced to a stage: **data**, **retrieval**, **generation**, **speech**, or **engineering**.

## Engineering bugs (found and fixed)
1. **Schema assumption.** Code used `author_name`; the real field was `authorName` → KeyError. Lesson: print the schema before writing logic.
2. **Colab secrets.** Secret named `HF_token` instead of `HF_TOKEN` (names are case-sensitive); Gemini secret had name and value swapped.
3. **Devanagari vowel forms.** First cleaning regex searched for "उवाच" (independent vowel उ) and missed sandhi forms like भगवानुवाच, where उ becomes the vowel sign ु — a different Unicode character. My first check script had the same blind spot and reported 0 problems. Fixed with `[उु]वाच`.
4. **Retry logic.** First version retried every error with backoff, including a 400 "unexpected model name format" config error → ~5 min wasted per question. Fixed: retry only 429/5xx, fail fast otherwise.

## Data quirks (source dataset)
5. **Split word in 2.22.** `जीर्णा न्यन्यानि` should be `जीर्णान्यन्यानि`; transliteration split the same way. Hard to detect automatically; not fixed. Watch for it in speech evaluation.
6. **Vowel sign before consonant (25 of 701 verses, 3.6%).** After a halant, ि is stored before the next consonant, e.g. 18.6 `निश्िचतं` instead of `निश्चितं` — a known artifact of converting legacy Devanagari fonts in visual order. Affects 6.40 (a gold verse) and 18.6/3.25 (frequently retrieved). The LLM quotes the source exactly, so the error reaches the answer and would be mispronounced by TTS. **Fix:** regex `्ि(.)` → `्\1ि`, applied at TTS preprocessing only (retrieval eval stays frozen). Verified on 18.6, 6.40, 2.7; 0 occurrences left after the fix.
   - Affected: 2.7, 3.2, 3.5, 3.18, 3.25, 5.1, 6.40, 7.3, 7.17, 7.24, 10.14, 11.6, 11.22, 12.17, 12.19, 13.5, 13.10, 13.11, 14.26, 16.11, 17.17, 18.6, 18.40, 18.68, 18.69
   - Lesson: when a quote looked wrong, I checked the source before blaming the LLM — the model had copied it exactly.

## Retrieval misses (bge-m3, Sanskrit + English) — 4 of 33 answerable
Strict Recall@5 = 0.879 (29/33). After manual review, 30/33 (0.909) retrieved a valid answer. Labels were not changed.
7. **Q1 (label miss).** "Acting without attachment to results": gold 2.47 at rank 15; retrieved 18.6, 3.9, 3.25 also teach this. The Gita repeats themes across chapters, so single-verse gold labels undercount correct retrieval.
8. **Q11 (real miss).** "Why does Krishna take birth again and again?": matched rebirth of beings (8.19, 14.3), not avatar (4.7–4.8, rank 16). The translation says "I manifest Myself" — no avatar/incarnation wording.
9. **Q21 (real miss).** "Krishna's final instruction about surrender": 18.66 at rank 16. Query says "surrender", verse says "take refuge"; "final" is positional knowledge not present in the text.
10. **Q28 (real miss, Hindi).** "भगवान अवतार क्यों लेते हैं?": 4.7–4.8 at rank 23. Same verses missed in English too → cause is verse wording, not query language.
- **Conclusion:** BM25 would not fix these (query words absent from the verses). Candidates: query rewriting, reranking top-20, adding a Hindi translation.

## Refusal / unanswerable behaviour (retrieval scores)
11. **Lexical trap: "How do I make paneer butter masala?"** → 4.24 (0.43) because the verse mentions "melted butter (ghee)".
12. **Name overlap: "Why did Draupadi marry five husbands?"** → 1.18 (0.48), which literally names "sons of Draupadi". Same epic, so only the LLM gate can reject it.
13. **Hindi score offset.** Same Ravana question: EN 0.43 vs HI 0.52. Hindi answerable mean 0.624 vs English 0.596. Likely from Devanagari overlap with the Sanskrit in each chunk. A per-language threshold (EN 0.45, HI ~0.53) would fit but overfit with one Hindi unanswerable question → kept one threshold.
14. **Meta questions** ("When was the Gita written?", "Who first translated it?") match "imparting teaching" verses (15.20). The embedder doesn't separate "about the Gita" from "in the Gita".

## Hosted LLM availability
15. **Free-tier Gemini 503s.** gemini-3.8-flash returned repeated 503 "high demand" (~6 min per question); several Flash models were affected. Switched to gemini-3.5-flash-lite. A practical argument for a self-hosted backend beyond the bonus.

## Generation (gemini-3.5-flash-lite, 40 questions)
16. **Retrieval miss → safe refusal, not hallucination.** Q11, Q21 and Q28 (the 3 real retrieval misses) were refused by the LLM ("the provided verses do not state…") instead of being answered from the model's own knowledge of 4.7/18.66. Good grounding, but still an end-to-end failure: the user gets no answer. Fix belongs in retrieval.
17. **Hindi answer with English words (Q31).** "…यह indestructible और eternal…" — the LLM copied words from the English translation into a Hindi answer. A Hindi TTS voice will mispronounce them (generation → speech failure). Fix: prompt rule "Hindi answers use only Hindi words".
18. **Literal context carried over (Q29).** User asked how to stay even in pleasure and pain; the answer, faithful to 2.38, says "…युद्ध में लग जाना चाहिए" (engage in battle). Faithful but unhelpful for a general user; 2.48 was the better verse. Generation should prefer the verse that fits the user's situation.
19. **Inconsistent tag case (Q9).** Gemini closed a quote with `</Sa>` instead of `</sa>`. The quote checker missed it (reported 29/30 answers with a quote), and the TTS segmenter would have missed it too, so the Sanskrit would be read by the English/Hindi voice. Fix: match tags case-insensitively (`re.I`) in both the metric and the TTS script-switching code. Lesson: never trust an LLM to follow a markup format exactly; parse defensively.
20. **Q1 cites no gold verse** (18.6, 18.9, 3.25, 4.22 instead of 2.47) because 2.47 wasn't retrieved. The answer is correct — same label-incompleteness issue as #7.

## Generation (Qwen3-8B 4-bit, self-hosted)
21. **Wrong answer language.** 6 of 9 Hindi questions (Q26, Q28, Q30, Q31, Q32, Q40) answered in English. Gemini: 9/9 correct. Violates "answer in the question's language".
22. **No Sanskrit quotes.** 0/30 answers contain a `<sa>` quote despite the prompt rule; Q29 quoted in plain single quotes, which the TTS segmenter would not detect.
23. **Misapplied verse with a garbled word (Q27).** "क्रोध से मनुष्य का नाश होता है जैसे मोंट अग्नि में जलते हैं" — "मोंट" looks like a garbled rendering of "moths", taken from retrieved verse 11.29 (moths rushing into a fire = beings rushing into Krishna's mouths at the end of the war). Qwen attached that image to anger, which 11.29 is not about, and cited it. Not invented from nothing, but an unfaithful use of a retrieved verse plus a broken Hindi word.
24. **Wrong claim inside a refusal (Q11).** "Krishna does not take birth again and again. He is eternal and unborn (BG 2.21)." It refuses (`supported: false`) but asserts something the Gita contradicts (4.8: "I am born in every age") and attaches 2.21, which is about the Self, not Krishna. Gemini gave a clean refusal here.
25. **Citation format not followed (10/30 answers).** Qwen wrote `"BG 2.62"` instead of the required `"2.62"` in `cited_verses`, so the automatic check flagged them as outside the retrieved set. After normalizing the prefix, **all 30 citations come from the retrieved verses** — no invented references. Lesson: normalize model output before scoring; a raw check reported a false hallucination rate of 33%.
25b. **False claims inside refusals (Qwen Q28, Q37).** Q28: "The Bhagavad Gita does not explicitly state why the Lord takes avatars" — false about the whole Gita (4.7–4.8 state it); Gemini correctly scoped its refusal to "the provided verses". Q37: "The Gita was not written in a specific time period" — an unsupported factual claim. Lesson: a refusal can still be unfaithful; the prompt should force refusals to talk only about the provided verses.
25c. **Misplaced citation (Qwen Q13).** "When the mind is conquered it becomes a friend (BG 6.5)" — that idea is in 6.6; 6.5 only says the self is one's own friend and enemy.
26. **Very short answers** (Q19, Q24, Q33: one sentence, no quote).
22b. **Speech consequence of #22.** Qwen's Q9 quote in plain quotes becomes part of the English segment after text prep, so the English voice would read the Sanskrit. Shows why the `<sa>` markup matters end to end.

## Speech preparation
28. **No Hindi number words.** `num2words(lang="hi")` isn't supported, and my code silently fell back to digits ("अध्याय 2, श्लोक 63"), so a Hindi answer could have had digits read unpredictably. Caught in the text-prep test before any audio was generated. Decision: read verse references in English in every answer ("chapter two, verse sixty-three"), which keeps one consistent, unambiguous form. Trade-off: Hindi answers contain a short English phrase. Lesson: a silent fallback hides failures — print a test case for every language path.
29. **Dependency conflict in Colab (engineering).** Installing parler-tts downgraded `protobuf` to 4.25.9; `transformers` then tried to import Colab's preinstalled TensorFlow, which needs protobuf ≥ 6, and crashed with `cannot import name 'runtime_version' from 'google.protobuf'`. Fix: set `USE_TF=0` / `TRANSFORMERS_NO_TF=1` and uninstall TensorFlow (unused here), then restart the session. Same root cause as running Parler and Indic-Speak in separate sessions: TTS libraries pin old versions of shared packages. A second failure from the same downgrade appeared later: the Parler model loaded, but its tokenizer (sentencepiece) also needs the newer protobuf. Fix: upgrade protobuf after installing parler-tts, then restart the session.

## Speech (listener findings)
30. **Mixed-language words unclear (MMS, Q31).** In "…यह indestructible और eternal है", "और" and "eternal" were unclear. The sentence is split across the Hindi and English MMS models word by word, so prosody breaks at each switch. Root cause starts in generation (failure #17: English words inside a Hindi answer). Rated 4/5.
31. **Abrupt cut at script switches (MMS, Q1).** Each segment is synthesized separately and joined with a fixed 0.3 s pause, so the voice changes and the rhythm resets at every Sanskrit↔English boundary. Fix: cross-fade or a single multilingual voice (Indic-Speak shares speakers across Hindi and English).
32. **US-accented English (MMS, Q14).** The MMS English model is trained on US English; listeners expect Indian English for this content. Not a pronunciation error, but a naturalness issue.
33. **Swallowed words in a Hindi sentence (Parler, Q40).** "…उल्लेख नहीं है, इसलिए प्रश्न का उत्तर … देना संभव नहीं है" glitched with words dropped. Parler samples with `do_sample`, so output varies run to run; a long single chunk may also hurt. Rated 4/5.
34. **Speed on CPU (Parler).** 30× slower than real time (Q26: 44 s of audio took 20.6 minutes). Unusable for the demo without a GPU.

## End-to-end demo (12 sample questions)
35. **Retrieval miss → refusal: "What does Krishna say about moderation in food and sleep?"** Retrieved 11.42, 6.33, 10.18, 16.1, 1.22 (top score 0.57) — none of 6.16–6.17, which answer it directly; the LLM correctly refused. The eval question "Can someone who eats or sleeps too much succeed in yoga?" did hit 6.16–6.17, because its words ("eats", "sleeps") match the translation; "moderation in food" does not. Same vocabulary-mismatch pattern as #8–#10. Traced to retrieval.
36. **Over-strict refusal with content (Q "How can I control my anger?").** The LLM set `supported: false` ("the text does not contain specific instructions on the practical method") but still wrote a useful answer with quotes from 16.21, 2.63 and 18.53 (abandon anger; anger leads to delusion). So the flag and the text disagree, and the audio reads a half-refusal. Traced to generation: the prompt doesn't define partial support. Fix: allow `supported: true` when the verses give guidance even if not a step-by-step method, or add a `partial` state.
37. **Misquoted Sanskrit (Q "acting without attachment").** Gemini wrote "कार्यामित्येव" where 18.9 has "कार्यमित्येव" (an extra ā vowel sign). The only non-verbatim quote across 12 demo answers and 40 eval answers. Traced to generation; the quote check flags it (it now runs in the demo too, see `samples.md`, sample 1).
38. **Partial retrieval: "What qualities make a devotee dear to Krishna?"** The core list (12.13–12.19, each ending "…is dear to Me") was not retrieved; the answer used 12.20 and 7.17, which are related but miss most qualities. Top scores were low (0.53–0.55). Traced to retrieval; a reranker or verse-window chunks (12.13–12.20 as one unit) would help.
39. **Redundant quoting (Q "own duty").** The same half-verse (3.35 = first line of 18.47) was quoted three times. Faithful but repetitive, and it lengthens the audio. Traced to generation.
40. **Free-tier latency.** Three of 12 generations hit 503 "high demand" retries (26–70 s instead of ~1 s). Traced to the hosted API, not the pipeline.

## Measurement bug
27. **Generation timer included the rate-limit sleep.** `run_backend` recorded time after the 13 s sleep, so Gemini's 19.1 s average also counts the wait and 503 retries. To re-measure per question in the demo.

## Speech preparation, found in review
41. **Sanskrit letters silently dropped (speech).** The Hindi MMS vocabulary has no ङ, ऋ, ॠ, ळ, ॐ or ऽ, and its tokenizer drops unknown characters without an error. 258 of 701 verses contain at least one (ङ 79, ऋ 3, ऽ 196). Demo samples 1, 3 and 4 were affected: सङ्गं was read as "स्गं" (also अहङ्कारं, कूर्मोऽङ्गानीव). My listening test didn't catch it. **Fix:** respell before synthesis (ङ् → ं, ङ → ंग, ऋ → रि, ॠ → री, ळ → ल, ॐ → ओम्, ऽ removed) and check every chunk against the voice's vocabulary; `speak()` prints a warning if anything would still be dropped. Verified with the MMS tokenizer: 0 of 701 verses and 0 of 52 answers have dropped letters after the fix. Lesson: same as #28, a silent fallback hides failures.
42. **Plain numbers misread (speech).** Only verse references were turned into words. The English MMS vocabulary has the digits 0–6 only, and the Hindi one 0–4 and 8, so "18 chapters and 700 verses" became "1 chapters and 00 verses". None of the 52 answers had a plain number, but any answer with one would have been wrong. **Fix:** every number becomes words before synthesis: English via num2words, Hindi via a number table (num2words has no Hindi, see #28), plus Devanagari digits, ordinals, decimals and verse ranges ("6.16–17" → "chapter six, verses sixteen to seventeen").

43. **Library versions clash when Parler moved into the demo (engineering).** parler-tts pins `transformers==4.46.1`, but the latest sentence-transformers (6.x) needs `transformers>=5`, so installing both left transformers 5.x and Parler failed with `ImportError: cannot import name 'isin_mps_friendly'`. A second run kept 5.x because pip skipped the already-installed parler-tts. **Fix:** pin `transformers==4.46.1` and `sentence-transformers==5.1.2` (the last release that allows transformers 4.x), then restart the session. Lesson: pin versions explicitly when two libraries need different major versions of a shared dependency.

## Speech (listener findings, final demo with Indic Parler-TTS)
44. **English words unclear (Parler, English voice).** "longing" and "limbs" (sample 4), "regard" and "exceedingly" (sample 5), "one's own nature" (sample 6); the English voice also sounds flat compared with the Sanskrit voice. Rated 4/5 each. Traced to speech: Indic Parler is trained mainly on Indian languages, and its English speaker is its weakest. Fix: try other English speaker descriptions, or route English segments to a separate Apache-2.0 English TTS.
45. **Hindi word mispronounced (Parler, Hindi voice).** "आनंदित" in sample 8. Rated 4/5. Traced to speech. Fix: test the other Hindi speakers; add a pronunciation respelling if one word keeps failing.

Still open: the split word in 2.22 (#5).
