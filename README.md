# FTEC5660 Homework 5: A Self-Improving Analyst

An equity research desk answers questions about company annual reports in its
own **house style**. For example, it may always answer "the change in revenue"
as a percentage, or "growth over three years" as an average per year. The
house style is **not written down anywhere**. New analysts learn it by being
corrected.

In this homework your LLM analyst learns the house style the same way. You
build a **self-improving loop** (Pattern 16, Learning and Adaptation; Tutorial
11, Part 3):

```
   instructions ──► answer last quarter's questions ──► compare with the desk
        ▲                                                       │
        │ keep the new version only if it scores better         ▼
   new instructions ◄────────── an optimizer LLM reads the mistakes
```

**We grade your loop, not your instructions.** Task 1 runs your `improve()`
on a different desk (also a research desk, with the same kinds of questions)
whose house style is different. Rules you copy by hand from this desk's
answers will not help there: only a loop that really learns will.

## The data

`public_desk/` is the Harbour Equity Research desk:

| File | Questions | What it is for |
| --- | --- | --- |
| `learn.json` | 80 | last quarter's questions **with the desk's answers**: find the mistakes here |
| `check.json` | 100 | more answered questions: test a new version here before you keep it |
| `test.json` | 100 | new questions, used only at the end to print your score |

Each question is about a **real** table and its notes from a company's annual
report (from the TAT-QA dataset, see below). One item looks like this (shortened):

```json
{
  "id": "L000",
  "report": "TABLE\n | 2019 | 2018\nPackaging | 110 | 102\n...\n\nTEXT\n[1] ...",
  "question": "What was the average Packaging over 2018 and 2019?",
  "answer": 106.0
}
```

`answer` is always a number: an amount in the units of the table, or a
percentage written as a number (12.5 means 12.5%). An answer is **correct** if
it is within 0.5% of the desk's number (or within 0.01). So **do not round**:
3.0 for 3.0221 is wrong. Watch for optimizer rules like "round to one decimal".

## Setup

You need **Python 3.10 or newer** (on a Mac, the built-in `python3` may be 3.9:
install a newer Python, e.g. from python.org, and use `python3.12 -m venv .venv`).

```bash
git clone <your fork's url>
cd FTEC5660-HW5
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
echo "DEEPSEEK_API_KEY=your_key_here" > .env
python3 hw5.py --desk public_desk
```

The runner evaluates the retained instructions on `test.json` and writes:

- `best_instructions.txt`: the instructions your loop kept,
- `history.csv`: one row per round of your loop,
- `results.csv`: every test question with your answer and the desk's answer.

A full run with a working loop takes about 5-15 minutes and about US$0.30-0.50
of DeepSeek credit.

## What you write

In `hw5.py`:

| Part | Must you change it? | What it is |
| --- | --- | --- |
| `improve(llm, llm_creative, learn, check, max_rounds)` | **yes** (`### YOUR CODE HERE`) | your self-improving loop; returns `(best_instructions, history)` |
| `INITIAL_INSTRUCTIONS` | optional | where the loop starts (do **not** write this desk's house style here) |
| `answer(llm, instructions, item)` | optional | how the analyst answers one question; e.g. ask for a formula and compute it with `calc()` |

`llm` (temperature 0) answers the questions. `llm_creative` (temperature 0.8)
is for your optimizer, which writes new instructions. Useful helpers, all
provided:

| Helper | What it does |
| --- | --- |
| `score(llm, instructions, items)` | answers every item, returns `(accuracy %, rows)`; each row has `id`, `question`, `report`, `model_answer`, `correct_answer`, `correct` |
| `mistake_text(row)` | one wrong row as text, ready for your optimizer prompt |
| `ask(llm, system, user)` | one model call, returns the reply text |
| `parse_json(text)`, `to_float(x)` | read the model's JSON reply / a number |
| `calc(formula)` | a safe calculator: `calc("(169.8 - 157.5) / 157.5 * 100")` |

Limits (set in `hw5.py`, the same when we grade): at most **5 rounds** and
**1,500 model calls** in `improve()`. After 1,500 calls the model returns empty
replies, so stop before that. One `score()` on `check.json` is 100 calls.

## Data source

The tables and their notes come from TAT-QA (Zhu et al., "TAT-QA: A Question
Answering Benchmark on a Hybrid of Tabular and Textual Content in Finance",
ACL 2021, <https://github.com/NExTplusplus/TAT-QA>), licence CC BY 4.0. The
questions and the desks' answers were written for this course.

## Homework 5 solution

### Tasks 1 and 2 · Learning the desk’s conventions

```mermaid
flowchart TD
    A["Score the initial instructions on check"] --> B{"Start another round?"}
    B -->|Yes| C["Score the incumbent on learn or reuse its cached answers"]
    C --> D{"Any learn errors?"}
    D -->|Yes| E["Sample errors and successes by question stem"]
    E --> F["Optimizer writes a complete replacement prompt"]
    F --> G["Score the candidate on all 100 check questions"]
    G --> H{"Higher than the incumbent?"}
    H -->|Yes| I["Adopt candidate and invalidate cached learn answers"]
    H -->|No| J["Keep incumbent and rotate examples"]
    I --> B
    J --> B
    D -->|No| K["Return incumbent"]
    B -->|No| K
    K --> L["Evaluate once on test"]
```

The analyst uses one call to identify table values and express the answer as arithmetic. The supplied calculator evaluates the expression at full precision. For each of the six question stems, the optimizer sees up to three mistakes and one success, with their reports and desk answers. It is asked to substitute actual values, check another example where possible, and state a reusable formula with its units and sign. A candidate replaces the incumbent only on a strictly higher check score. A tie counts as a rejection. The loop stops after three proposals, two consecutive rejections, a perfect check score, an error-free learn pass, or an empty optimizer response. It also checks a 15-minute elapsed-time threshold before starting each round after the baseline. With the supplied split sizes, the maximum training cost is 643 calls (100 baseline calls plus three rounds of at most 80 + 1 + 100). Test evaluation uses a separate 100 calls.

### Public results

![Check accuracy rose from 36 percent at baseline to 90 percent in round one and 100 percent in round two.](check-scores.svg)

Both rewrites were accepted. A perfect second-round check score triggered early stopping. On the separate public test set the retained instructions answered **99 of 100** correctly. Training used 462 model calls, and the full run took 1.7 minutes. The chart shows the candidate accuracy recorded in each row of [history.csv](history.csv). Predictions and reference answers are in [results.csv](results.csv).

#### What the optimizer learned

| Question wording | Convention in the retained instructions |
| --- | --- |
| Change | Divide the signed difference by the magnitude of the earlier value and multiply by 100. |
| Growth | For positive endpoints spanning multiple years, use compound annual growth, with the year difference as the number of periods. |
| Change in share | Compute the component-to-total fraction within each year. Subtract the earlier fraction from the later one and multiply by 100 to obtain percentage points. |
| By how much | Give an amount in table units. For an increase, subtract earlier from later. For a decrease, subtract later from earlier. |
| Average | Take the arithmetic mean over the named years. |
| Ratio | Divide the first named value by the second and report the decimal quotient. |

The first rewrite gave every “by how much” question a later-minus-earlier formula. That gives a negative number for a decrease, while the desk asks for the magnitude of the decrease. Round two separated the two verbs. The final prompt introduced no rounding step. One rule deserves caution on a new desk: for growth from a zero starting value it substitutes a difference in table units for an undefined percentage. A perfect aggregate check score cannot establish that fallback for unseen cases. [Full retained instructions](best_instructions.txt)

#### One remaining error

In **T082**, the question asks how Asia Pacific revenue as a share of Total Americas changed from 2017 to 2018. The table lists years in descending order. The correct calculation is `100 × (370.1 / 871.1 − 358.7 / 871.9) = 1.34647` percentage points, matching the reference value of 1.3465. The analyst returned 14.60557. Substituting the adjacent **2019** Asia Pacific value, 485.6, for the **2018** value, 370.1, reproduces its answer exactly. That points to a wrong-year numerator. The saved results contain only the numerical prediction, so the lookup error is inferred from the table. Exact arithmetic cannot correct a misread cell.

### Task 3 · Guidelines for human–AI collaboration

1. **Work one example before delegating.** For a two-year comparison, I would label the row, years, denominator and units on paper. That gives me an independent way to challenge a polished answer, especially when both an amount and a percentage sound plausible.
2. **Give feedback that distinguishes competing explanations.** If a ratio is one, reversing its operands gives the same answer. I would choose another case with unequal values before accepting a general rule. A useful correction explains what observation would change my mind.
3. **Divide responsibility at the point where each party can check the work.** A model can locate a table entry and propose an expression. A calculator can evaluate it. I remain responsible for deciding whether the expression answers the business question and for disclosing ambiguity that the numbers cannot resolve.
4. **Preserve the option to roll back.** Save the old instructions, evaluate a proposed change on separate examples, and inspect a regression even if the total score improves. In an analyst handoff, I would include one difficult case and its calculation so the next person can question the rule.
