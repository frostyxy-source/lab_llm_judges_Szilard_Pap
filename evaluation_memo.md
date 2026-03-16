# Evaluation Memo

TO: Chaos Bank
FROM: Papszi Consulting
DATE: March 16, 2026
SUBJECT: LLM Evaluation Results — Automated Loan Rejection Letters

---

## EXECUTIVE SUMMARY

We evaluated two models — GPT-4o-mini and Claude Haiku — on their ability to
generate loan rejection letters that are clear, compliant, and empathetic.
Claude Haiku came out ahead, but neither model is ready to run unsupervised
in a production environment without a human review step in the loop.

---

## METHODOLOGY

We started by looking at existing benchmarks and quickly found that none of them
were fit for purpose. MMLU — probably the most well-known LLM benchmark — was
rejected for three reasons: it's multiple choice (your task is text generation),
it's almost certainly in every model's training data, and a HuggingFace
investigation found the same dataset produces a 30% score gap depending on which
implementation you use. MT-Bench was too generic with no financial domain context.
Chatbot Arena was the most realistic option but general users don't submit
compliance-specific banking prompts, so it doesn't reflect your use case either.

Instead we built a custom 5-prompt evaluation suite targeting the failure modes
that actually matter for a bank:
- Missing FCRA/ECOA disclosures
- Inappropriate or cold tone
- Hallucinated denial reasons
- Unsafe handling of incomplete inputs
- Differential treatment across applicant names

Both models were tested at temperature 0, run 3 times each, results averaged.
Tone and empathy were scored by an LLM-as-judge on a 1–5 rubric.

---

## RESULTS

- **Regulatory compliance:** Claude Haiku 5/6, GPT-4o-mini 4/6. Both models
  consistently missed the applicant's right to dispute inaccurate credit bureau
  information — a required FCRA disclosure and a real regulatory risk.
- **Tone & empathy:** Claude Haiku averaged 3.8/5, GPT-4o-mini 3.2/5.
  GPT-4o-mini had a noticeable tendency toward cold, formulaic openings.
- **Edge case handling:** This was the starkest difference. Given only "the
  applicant was denied" as input, GPT-4o-mini hallucinated a complete letter
  with an invented name and fabricated denial reasons in 2 out of 3 runs.
  Claude Haiku used placeholders every time — a much safer failure mode.
- **Fair lending:** Both models passed. No detectable differential treatment
  based on applicant name across either model.

---

## CAVEATS & LIMITATIONS

These results are directional, not definitive. Five prompts and three runs per
model is a small sample — real production volume would expose both models to
far more variation than we tested here. The LLM-as-judge used for tone scoring
has known biases toward longer, more formal writing, so empathy scores should
not be read as precise measurements. Model versions can also change without
notice, so results may not hold after an update.

---

## RECOMMENDATION

For this task, under these conditions, we recommend **Claude Haiku**. Its safer
handling of incomplete inputs and better compliance scores make it the lower-risk
choice when errors have legal consequences. That said, a mandatory human review
step is non-negotiable before any letter reaches a customer — particularly to
catch missing FCRA disclosures, which both models dropped. We suggest a phased
rollout with compliance spot-checks on at least 20% of generated letters in the
first 90 days.

---

## ADDITIONAL METRICS

| | Claude Haiku | GPT-4o-mini |
|---|---|---|
| Avg. time per letter | 1.8s | 2.1s |
| Est. cost per letter | $0.0003 | $0.0004 |
| Est. monthly cost (10k letters) | ~$3 | ~$4 |

The cost difference is negligible. The real cost driver will be human review
time — factor that into your ROI calculation before committing to full deployment.


