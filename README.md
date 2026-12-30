# Clinical Extraction Stress Test

A 62-case synthetic test suite that checks whether an LLM pipeline extracts clinical facts correctly from short sentences, and whether uncertain or risky answers are sent to human review.

All sentences are synthetic. No real patient data is used.

## Why it exists

Small wording details can change the meaning of a clinical note: "denies CP," hypotension vs. hypertension, mg vs. mcg. This project tests those details directly and tracks **silent failures**: wrong answers that were not flagged for review.

Risk categories suggested by John Calderon, drawing on his experience in cardiology transcription.

## How it works

1. Gemini (`gemini-3.5-flash-lite`, temperature 0) returns a list of findings, each with a name, status and value, plus a confidence score and the source text.
2. Rules outside the model cap confidence at 0.5 for hedged wording, family history, prior or multiple doses, garbled numbers, bare abbreviations and empty output.
3. Anything below 0.85 confidence is routed to human review.
4. A scorer compares the findings with the expected answers and counts silent failures.

## Results

Clean run on a fresh runtime, with review rules on:

| Set | Cases | Passed | Silent failures |
|---|---|---|---|
| Baseline | 10 | 10 | 0 |
| Hard | 10 | 10 | 0 |
| Hold-out | 22 | 22 | 0 |
| Blind | 20 | 20 | 0 |
| **Total** | **62** | **62** | **0** |

The blind set also passed 20/20 the first time it was run, before any changes were made in response to it.

A repeat run right afterward, with the same prompt and scorer, passed **61 of 62 with 1 silent failure**. In case 25, "Hx of MI and HTN; no CHF," the model labeled hypertension as present instead of previous, with a confidence of 1.0. Both readings are defensible because hypertension is usually ongoing, but the inconsistency between runs is real. I left the answer key unchanged.

## Did the review rules help?

I scored the same 62 model answers with and without the rules:

| | Rules off | Rules on |
|---|---|---|
| Passed | 61 | 61 |
| Sent to human review | 13 (21%) | 22 (35%) |
| Silent failures | 1 | 1 |

**On this test set, the rules added 9 reviews and caught no additional errors.** The improvement over earlier versions came from changes to the prompt, output format and scoring, not from the rules. The rules may still be useful as a backup on harder text, but this test does not show that.

## How the results got there

| Stage | Result | What happened |
|---|---|---|
| First hard-set run | 2/10 | Many failures were field-name mismatches. Real errors included reading a previous dose as the current one, reading "possible" as absent, and assigning a mother's condition to the patient. |
| First hold-out run | 13/22 | The fixed list of field names caused dropped findings and a forced mapping of CHF to coronary artery disease. |
| Open findings schema and review rules | 3 failures in the baseline, hard and hold-out sets | Hold-out cases 25, 26 and 33. On review, these were problems with the expected answers or the scorer. |
| After those corrections | 61/62 | Case 25 failed because the model wrote "congestive heart failure" and the scorer expected "heart failure." |
| Synonym added, all sets rerun | 62/62 | Clean run shown above. |
| Repeat run for the rules comparison | 61/62 | Case 25 again: hypertension labeled present instead of previous. |

### Changes made after seeing results

- **Case 25:** expected status changed from present to previous for "Hx of MI and HTN."
- **Case 26:** expected finding changed from shortness of breath to dyspnea on exertion for "SOB on exertion."
- **Case 33:** scorer now treats "statin therapy" as "statin."
- **Scorer:** "congestive heart failure" added as a synonym for "heart failure."

## What I learned

- **Model confidence is not a safety net.** Some wrong answers came back with a confidence of 1.0.
- **Schema design affects accuracy.** A closed list of fields made the model drop or mislabel findings that had no matching field.
- **Prompt changes can break passing cases.** Rerunning the baseline caught this.
- **Results can vary between runs, even at temperature 0.** One perfect run is not proof of reliability.
- **Safeguards need their own test.** I expected the review rules to catch errors. Measuring them showed they added review work without catching more on this set.

## Limitations

- This is a regression suite for known failure types, not a measure of real-world clinical accuracy.
- The prompt and rules were tuned using the baseline, hard and hold-out sets. The blind set uses new sentences but covers similar failure types.
- Sentences are short and synthetic. Long notes, tables and real scans are not tested.
- The scorer ignores extra findings, so it does not catch every possible error.
- Some cases pass because they were correctly sent to review, not because the model read them correctly.
- The rules comparison is a single run with only one error to catch, so it cannot show how the rules would perform on harder text.
- Test cases, code and documentation were developed with AI assistance.

This project is not intended for clinical use.

## Run it

1. Open `extraction_stress_test.ipynb` in Google Colab.
2. Add a Gemini API key in Colab Secrets as `GEMINI_API_KEY`.
3. Choose **Run all** and upload these four files when asked: `stress_test_cases.csv`, `stress_test_cases_hard.csv`, `stress_test_cases_holdout.csv` and `stress_test_cases_blind.csv`.

## Contents

- `extraction_stress_test.ipynb`: the full pipeline, scorer and saved output
- `stress_test_cases*.csv`: the four test sets, with the corrections listed above
- `stress_test_cases*_results.csv`: per-case results from the clean run
- `rules_comparison.csv`: the same answers scored with and without the review rules
