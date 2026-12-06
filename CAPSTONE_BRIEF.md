# APA Capstone · Individual Project (December 2026 cohort)

**One real business decision, one dataset, one recommendation a CXO would act on.**
Pick a decision that a predictive model can improve — demand or sales forecasting, churn, time-to-event (retention,
maintenance), market basket, conjoint pricing, credit risk, fraud, or a problem from your own work. Use a public dataset or your
own (anonymised). Work through the course routine — Look → Test → Decide → Fix → Check — and end with a costed recommendation.

## Milestones

| When | What | How |
|---|---|---|
| **Wed 9 Dec 2026, 6 pm** | Topic + data identified | Fill the topic template (Annex A) and send it with the dataset link or file to *[submission channel]*. You get a **go / fix-and-resend / no-go** reply by Thursday noon, against the data-fitness test (Annex B). |
| **Sat 12 Dec 2026, 11:59 pm** | Final submission | (1) Data file(s) or link, with a short data dictionary. (2) Python working files: the notebook, built on [`Capstone_Template.ipynb`](Capstone_Template.ipynb), running top to bottom with outputs (Colab link accepted). (3) 1–5 slides with the results, written for a CXO audience (PDF or PPTX). |
| **Sun 13 Dec 2026** | Individual presentation | 5 minutes to present, 10 minutes of questions. Slot order is published on the 12th; be in the room one slot early. |

**Scope it to three days:** one target, one honest baseline, one model (two at most), one validation, one recommendation. A complete
small project beats an ambitious half-finished one — the rubric rewards honesty about limits, not model count.

## The CXO slides (maximum five — one minute each)
1. **The decision and your recommendation** — one sentence, with the number (₹, %, customers, months).
2. **What the model found** — one chart or table that carries the finding; no code, no jargon.
3. **How much to trust it** — the baseline you beat, how you validated, the interval or error rate, the limitations.
4. **What it costs and returns** — the economics of acting on it, and the main risk.
5. **Next step** — what you would need to deploy it (data, owner, monitoring).

## Assessment
The notebook and slides are marked on the hub's capstone rubric (problem framing 15 · data 15 · modelling and honest validation 25 ·
interpretation 15 · deployment readiness 10 · communication and costed recommendation 20). The presentation and Q&A are marked
separately on the 13th (Annex C): clarity for a non-technical audience, accuracy of claims and numbers, handling of questions, time
discipline. Weight of the capstone in the course grade: *[as per the course assessment scheme]*.

## Rules
- Individual work. AI assistance is allowed and must be declared in the notebook's first cell (what you used it for).
- Your framing must be your own: a public dataset is fine, reproducing its published kernel or tutorial is not. Cite the data source.
- No confidential or copyrighted data; anonymise anything from your workplace.
- The notebook must run end to end; a notebook that does not run is marked on what the slides can prove.
- Late submission: *[late policy — instructor to confirm]*.
- File names: `Capstone_<RollNo>_<Name>.ipynb`, `Capstone_<RollNo>_<Name>.pdf`, data in a folder or link of the same name.

**Data ideas if you have none:** UCI Online Retail II (market basket, forecasting); IBM Telco churn (churn, survival); Kaggle retail
or energy demand series (forecasting); a conjoint survey you run yourself on 20 classmates (pricing); the course `data/` folder in
this repository as a last resort.

---

## Annex A · Topic template for Wednesday (copy, fill, send)

| Field | Your answer | Example (Telco churn) |
|---|---|---|
| Decision | What will someone do differently because of the prediction? | Which customers get a retention offer next month |
| Target variable | The column you predict, and its unit | Churn in the next month (yes/no) |
| Who acts, when | The owner of the decision and its cadence | Retention manager, monthly contact list |
| Baseline | What the business does today without a model | Call everyone whose contract ends this month |
| Dataset | Name, source link, rows × columns, time span | IBM Telco, 7,043 × 21, one snapshot |
| Inputs known before the decision | Three to five candidate features | Tenure, contract type, monthly charges, support tickets |
| Cost of errors | A missed case costs …; a false alarm costs … | Missed churner ₹12,000 CLV; wasted offer ₹800 |
| Risk to the plan | The one thing that could stop you | No date column, so no time-based validation |

## Annex B · Data-fitness test (the Thursday go / no-go)
- The target variable exists in the data (or can be built from it without guessing) and is observed for every row.
- Enough rows for the question: roughly 500+ for classification or regression; 36+ periods for a monthly forecast, 2+ years for daily.
- At least three inputs that would be known before the decision is made — anything recorded after the outcome is leakage.
- A time or order column if the decision is time-based, so validation can respect time.
- You can state the baseline the business uses today in one sentence; if you cannot, the decision is not real yet.
- Fails one test → fix and resend by Thursday 6 pm (narrow the decision, find a target, change dataset). Fails two → switch to a suggested dataset.

## Annex C · Presentation and Q&A scoring (13 Dec, per student)

| Criterion | Weight | Exemplary | Developing |
|---|---|---|---|
| Clarity for a non-technical audience | 30% | Decision, finding, number and action land in 5 minutes without jargon | Method-first, audience lost, or over time |
| Accuracy of claims and numbers | 25% | Every number traceable to the notebook; limits stated before being asked | Numbers do not match the notebook, or claims outrun the evidence |
| Handling of questions | 25% | Answers the baseline, leakage, cost-of-error and "what would change your mind" questions with evidence | Deflects or guesses; cannot name the baseline |
| Time and visual discipline | 20% | ≤ 5 slides, one message each, finishes on time | Dense slides, reads from them, runs over |

**Standard questions the panel will ask every student:** What would the business do without your model? Where could leakage have
crept in? What does a wrong prediction cost, each way? What single piece of evidence would change your recommendation? Why this
model and not a simpler one?
