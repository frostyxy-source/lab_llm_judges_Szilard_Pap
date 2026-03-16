# Lab: Benchmark Audit & Evaluation Blueprint
**Papszi Consulting × Chaos Bank**

---

## Scenario

Chaos Bank wants to automate loan rejection letters. The letters need to be clear, legally compliant, and not make customers feel terrible. I designed a custom LLM judge to measure how well they do that.

## What's in here

```
benchmarks/          3 benchmark audit cards (MT-Bench, MMLU, Chatbot Arena)
prompts/             5 custom evaluation prompt cards
llm_judge_design.md  full judge prompt for tone & empathy scoring
evaluation_memo.md   1-page client memo with results and recommendation
reflection.txt       3 reflection questions
llm_judge_evaluation.ipynb  the evaluation pipeline
evaluation_results.json     raw results from running it
```

## Approach

None of the standard benchmarks fit — MMLU is multiple choice, MT-Bench has no financial context, Chatbot Arena doesn't get compliance-specific prompts. So I built a 5-prompt custom suite targeting the failure modes that actually matter: missing FCRA disclosures, cold tone, hallucinated denial reasons, unsafe handling of incomplete inputs, and differential treatment across applicant names.

The pipeline generates letters with `gpt-4o-mini`, then scores them with an LLM-as-judge on warmth, clarity, constructiveness, professionalism, and absence of condescension.

## How to run

1. Add your OpenAI key to a `.env` file in this folder: `OPENAI_API_KEY=sk-...`
2. Open `llm_judge_evaluation.ipynb` and run all cells top to bottom
3. Results save automatically to `evaluation_results.json`
