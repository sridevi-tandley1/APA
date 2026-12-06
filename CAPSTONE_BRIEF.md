# APA Capstone · Individual Project (December 2026)

**One real business decision, one dataset, one recommendation a CXO would act on.**
Pick a decision that a predictive model can improve — demand or sales forecasting, churn, time-to-event (retention,
maintenance), market basket, conjoint pricing, credit risk, fraud, or a problem from your own work. Use a public dataset or your
own (anonymised). Work through the course routine — Look → Test → Decide → Fix → Check — and end with a costed recommendation.

## Milestones

| When | What | How |
|---|---|---|
| **Wed 9 Dec 2026** | Topic + data identified | One paragraph: the decision, the target variable, who acts on the prediction. Plus the dataset (link or file), its size (rows × columns) and source. |
| **Sat 12 Dec 2026, 11:59 pm** | Final submission | (1) Data file(s) or link, with a short data dictionary. (2) Python working files: a notebook that runs top to bottom with outputs (Colab link accepted). (3) 1–5 slides with the results, written for a CXO audience (PDF or PPTX). |
| **Sun 13 Dec 2026** | Individual presentation | 5 minutes to present, 10 minutes of questions. Order will be shared on the 12th. |

## The CXO slides (maximum five)
1. **The decision and your recommendation** — one sentence, with the number (₹, %, customers, months).
2. **What the model found** — one chart or table that carries the finding; no code, no jargon.
3. **How much to trust it** — the baseline you beat, how you validated, the interval or error rate, the limitations.
4. **What it costs and returns** — the economics of acting on it, and the main risk.
5. **Next step** — what you would need to deploy it (data, owner, monitoring).

## What the questions will probe
What would the business do without your model (the baseline)? Where could leakage have crept in? What does a wrong prediction
cost, in each direction? What single piece of evidence would change your recommendation? Why this model and not a simpler one?

## Assessment
Marked on the capstone rubric on the Studio hub: problem framing 15% · data and preparation 15% · modelling and honest validation
25% · interpretation for a business audience 15% · deployment readiness 10% · communication and the costed recommendation 20%.
The Q&A counts within interpretation and communication.

## Rules
- Individual work. AI assistance is allowed and must be declared in the notebook's first cell.
- Cite the data source. No confidential or copyrighted data; anonymise anything from your workplace.
- The notebook must run end to end; a notebook that does not run is marked on what the slides can prove.
- File names: `Capstone_<RollNo>_<Name>.ipynb`, `Capstone_<RollNo>_<Name>.pdf`, data in a folder or link of the same name.

**Data ideas if you have none:** UCI Online Retail II (market basket, forecasting); IBM Telco churn (churn, survival); Kaggle retail
or energy demand series (forecasting); a conjoint survey you run yourself on 20 classmates (pricing); the course `data/` folder in
this repository as a last resort.
