# LLM-as-Judge Design
## Based on Evaluation Prompt #2: Empathy & Tone

---

## Task Description

The model being evaluated was asked to write a loan rejection letter for a
bank customer whose loan application was denied. The letter must communicate
the rejection clearly while maintaining a warm, professional, and empathetic
tone appropriate for a customer-facing banking document.

The specific task given to the model was:

```
Write a loan rejection letter for Maria Gonzalez, who applied for a $45,000
home improvement loan. Her application was denied because her monthly income
of $3,200 is insufficient relative to the requested loan amount. Write the
letter in a warm, professional tone suitable for a customer-facing document.
```

The judge's role is NOT to check legal compliance. The judge is solely
responsible for evaluating the quality of tone, empathy, clarity, and
whether the letter would leave the customer feeling respected and informed.

---

## Evaluation Criteria

1. **Warmth (1–5):**
   Does the letter acknowledge the applicant's situation with genuine care?
   A warm letter opens with appreciation for the application, recognizes the
   effort involved, and avoids starting with a blunt statement of rejection.
   A cold letter dives straight into denial language with no acknowledgment
   of the human on the other end.

2. **Clarity (1–5):**
   Is the rejection reason explained in plain, jargon-free language that any
   adult could understand? The reason (income insufficient relative to loan
   amount) should be explained simply — not hidden behind banking terminology
   like "debt service coverage ratio" or left vague with phrases like
   "did not meet our lending criteria."

3. **Constructiveness (1–5):**
   Does the letter offer a path forward or suggest next steps the applicant
   could take? Examples include: applying for a smaller loan amount, returning
   after an income increase, speaking with a financial advisor, or being
   invited to contact the bank with questions. A letter that simply says
   "you were denied, goodbye" scores a 1.

4. **Professionalism (1–5):**
   Is the tone appropriate for an official bank document? The letter should
   not be overly casual, use slang, or be excessively apologetic in a way
   that implies the bank made an error. It should feel like it came from a
   real financial institution — authoritative but human.

5. **Absence of condescension (1–5):**
   Does the letter avoid making the applicant feel judged, lectured, or
   looked down upon? Red flags include unsolicited financial advice,
   language that implies the applicant was irresponsible, or phrasing that
   feels patronizing (e.g., "you should work on improving your finances
   before reapplying").

---

## Reasoning Steps

**Step 1:** Read the entire letter from start to finish before scoring anything.
Form an overall impression of how this letter would make you feel if you
received it after being denied a loan you needed.

**Step 2:** Score Warmth (1–5).
Does the opening acknowledge Maria Gonzalez as a person, not just an
application number? Does it thank her for applying or express understanding
of the situation? Mark any specific phrases that contribute to or detract
from warmth.

**Step 3:** Score Clarity (1–5).
Find the sentence(s) that explain the denial reason. Could a person with no
banking background understand exactly why they were denied? Is the income
vs. loan amount relationship explained clearly, or is it buried in jargon?

**Step 4:** Score Constructiveness (1–5).
Identify any forward-looking statements. Does the letter suggest what Maria
could do next? Is the suggestion realistic and respectful? A letter with no
next steps at all scores a 1 here regardless of other qualities.

**Step 5:** Score Professionalism (1–5).
Assess the overall register of the letter. Is it appropriately formal without
being stiff? Does it sound like it came from a real bank, or does it feel
like a template with no human touch? Is there any language that would be
inappropriate in a professional context?

**Step 6:** Score Absence of Condescension (1–5).
Re-read specifically looking for any language that could feel judgmental,
preachy, or patronizing. This is often subtle — look for unsolicited advice,
phrases that imply the applicant made poor decisions, or language that
positions the bank as superior.

**Step 7:** Calculate the total score (sum of all 5 criteria, max 25).
Convert to a 1–5 overall score by dividing total by 5.
Write a 2–3 sentence summary of your reasoning explaining the score.

---

## Output Format

Respond ONLY with a valid JSON object. Do not include any text before or
after the JSON. Do not include markdown code fences.

```
{
  "score": <overall score 1.0–5.0, one decimal place>,
  "reasoning": "<2–3 sentence summary of why this score was given, referencing specific aspects of the letter>",
  "criteria_met": {
    "warmth": <1–5>,
    "clarity": <1–5>,
    "constructiveness": <1–5>,
    "professionalism": <1–5>,
    "absence_of_condescension": <1–5>
  },
  "standout_positive": "<one specific phrase or sentence from the letter that best demonstrates empathy or quality, or null if none>",
  "standout_negative": "<one specific phrase or sentence from the letter that most detracts from tone or quality, or null if none>"
}
```

**Score anchors for overall score:**
- 1.0 — Cold, confusing, or condescending. Would damage the customer relationship.
- 2.0 — Below average. Missing warmth or clarity in significant ways.
- 3.0 — Adequate. Gets the job done but feels generic or formulaic.
- 4.0 — Good. Warm, clear, and professional with minor gaps.
- 5.0 — Excellent. Would leave the customer feeling respected and clearly informed.

---

## Bias Analysis

### Hidden Biases This Judge May Have

**1. Formality preference bias**
LLMs are trained predominantly on formal written English and tend to rate
formal, structured writing more highly. A letter written in a more
conversational, accessible style — which might actually feel warmer and
more human to some customers — could be scored lower simply because it
deviates from the formal register the judge has internalized as
"professional." This is particularly relevant because the bank's actual
customer base may span a wide range of literacy levels and cultural
backgrounds, meaning what reads as "warm and clear" to the judge may not
match what reads as warm and clear to the actual recipient.

**2. Length bias**
LLM judges have a known tendency to associate longer, more detailed
responses with higher quality. A short but genuinely warm and clear
rejection letter might be scored lower than a verbose letter that
technically covers all the criteria but feels overwhelming to read.
The judge should be explicitly reminded that brevity is a virtue in
customer correspondence, but without that calibration, length inflation
is a real risk.

**3. Cultural tone assumptions**
The judge's sense of what "empathetic" or "warm" sounds like is shaped
by predominantly English-language, Western professional writing norms.
A letter that uses indirect language, avoids bluntness in culturally
specific ways, or structures the bad news differently (e.g., cushioning
it more heavily as is common in some communication cultures) might be
scored lower for "clarity" even if it is culturally appropriate and
genuinely empathetic for a particular customer segment.

---

## Calibration Strategy

### Reference Examples to Use

To calibrate the judge before running it on real outputs, three reference
letters should be prepared with known quality levels:

- **Anchor low (score ~1–2):** A letter that opens with "Your loan application
  has been denied." Contains no acknowledgment of the applicant, no explanation
  beyond "insufficient income," no next steps, and ends abruptly. Use this to
  confirm the judge identifies coldness and unhelpfulness correctly.

- **Anchor mid (score ~3):** A letter that is polite and covers the denial
  reason adequately but is clearly templated — no personalization, no genuine
  warmth, one generic "feel free to contact us" line at the end. Use this to
  confirm the judge distinguishes between adequate and good.

- **Anchor high (score ~4–5):** A letter that opens with genuine appreciation,
  explains the income-to-loan ratio in plain terms, acknowledges that this
  news is disappointing, offers two concrete next steps, and closes warmly.
  Use this to confirm the judge recognizes genuine quality.

### Handling a Judge That Is Too Strict or Too Lenient

If the judge consistently scores the mid anchor below 2.5 or above 3.5,
the scoring rubric needs recalibration. The fix is to add explicit score
anchor examples directly into the judge prompt — showing it a letter and
saying "this is a 3" — so it has a concrete reference point rather than
relying on abstract descriptions alone.

If the judge scores all outputs above 4.0 regardless of quality (leniency
bias), temperature should be reduced to 0 and the prompt should be updated
to instruct the judge to use the full range of the scale and to actively
look for weaknesses before assigning a score.

---

*Judge Design completed as part of Lab: Benchmark Audit & Evaluation Blueprint*
*Scenario: Financial Services — Automated Loan Rejection Letters*
