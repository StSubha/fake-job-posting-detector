# 🔍 FraudShield — Fake Job Posting Detector

A machine learning model that flags job postings as fraudulent or genuine by
fusing posting text with structured metadata, wrapped in an interactive
Streamlit screening dashboard.

Built as a team project (Team Neural Nexus) for B.Sc. Data Science —
Machine Learning and Predictive Analytics.

## Problem

Job scams target 14M+ job seekers annually and cost over $2B/year in the US
alone (FTC estimate). Fraudulent postings closely mimic real ones, so manual
review is slow, inconsistent, and doesn't scale across thousands of postings
a day. This project builds a model that reads both a posting's text and its
structured metadata to flag suspicious listings automatically, before a job
seeker applies.

## Dataset

[EMSCAD](https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction)
(Employment Scam Aegean Dataset) — 17,880 real job postings, 866 labeled
fraudulent (4.8%). Heavily imbalanced binary classification.

**Fields used:**
- Text: `title`, `company_profile`, `description`, `requirements`, `benefits`
- Structured: `employment_type`, `required_experience`, `required_education`,
  `industry`, `function`, `department`
- Binary signals: `telecommuting`, `has_company_logo`, `has_questions`
- Target: `fraudulent` (0 = real, 1 = scam)

## EDA Findings

Missing structured signals turned out to be genuine fraud indicators, not
just noise:
- No company logo → **8x higher fraud rate** (15.9% vs 2.0%)
- No screening questions → **2.4x higher fraud rate** (6.8% vs 2.8%)
- Telecommuting roles → **1.8x higher fraud rate** (8.3% vs 4.7%)

These are correlations the model can use, not proof of causation — a
missing logo doesn't cause fraud, but it's statistically associated with it
in this dataset.

## Feature Engineering

1. **Text fields** concatenated and passed through a **TF-IDF vectorizer**
   (5,000 features, English stopwords removed, `min_df=2`)
2. **Structured fields**: 6 categorical columns one-hot encoded, plus 6
   "missingness" flags (whether a field was left blank), each validated with
   a chi-square test before inclusion
3. Combined via **`scipy.sparse.hstack`** into a single feature matrix,
   cast to `float32`

**Leakage safeguard**: the TF-IDF vectorizer is fit only on the training
text and reused in transform-only mode on the test set — test data never
influences the vocabulary or IDF weights. Missingness flags are computed
before NaNs are filled, with identical logic mirrored between the training
notebook and `predict.py`.

## Model

**Logistic Regression** with `class_weight='balanced'` to account for the
95/5 class imbalance.

**Why Logistic Regression over Random Forest / XGBoost**: it's a linear
model, so every prediction traces back to exactly which words and fields
pushed the score up or down. For a fraud-screening tool, that
explainability matters as much as raw accuracy — the deployed model needs
to justify its verdicts, not just produce them.

## Results

| Metric | Score |
|---|---|
| PR-AUC | 0.89 |
| Precision (Fraud class) | 61% |
| Recall (Fraud class) | 90% |

**Why recall is prioritized over accuracy or precision**: the two error
types have very different costs here.
- **False negative** (missing real fraud) → a job seeker applies, shares
  personal data, or pays a fake "fee" — real, avoidable harm.
- **False positive** (flagging a real posting) → goes to manual review, an
  inconvenience, not a harm.

Given that asymmetry, the model is tuned to catch as much real fraud as
possible (90% recall), even at the cost of more false alarms (61%
precision — meaning 4 in 10 flagged postings are false alarms). This makes
the tool suited for **review support, not automatic rejection**.

PR-AUC (not ROC-AUC) is used as the summary metric because ROC-AUC can look
misleadingly strong on imbalanced data — it credits the model for the huge
number of easy true negatives. PR-AUC focuses specifically on how well the
model handles the rare, high-stakes positive (fraud) class.

## Explainability

Because the model is linear, its own coefficients double as an explanation.
Top words/fields pushing toward **Fraud**: `money`, `earn`, `financing`,
`"$000" salary claims`, `link`. Top signals pushing toward **Legitimate**:
`team`, `companies`, `search`, `aptitude`, `growing`.

The Streamlit app surfaces the top contributing features for each
prediction directly from these model weights — no LLM involved, so every
explanation is traceable to an actual learned coefficient.

## The App

An interactive Streamlit dashboard with:
- **Live KPI strip** — PR-AUC, precision, recall, and fields-tracked, pulled
  from the held-out test run
- **Posting details form** — 10 fields across text and structured inputs
- **Paste-to-autofill** — paste raw posting text and a regex-based parser
  guesses employment type, experience, and education. This is explicitly
  labeled as a heuristic, not AI-powered, and always reviewable/editable
  before submitting
- **Result panel** — verdict, fraud probability, and the top contributing
  reasons for that specific prediction

## Tech Stack
Python, pandas, scikit-learn, scipy, Streamlit, joblib

## How to run locally
```bash
git clone https://github.com/StSubha/fake-job-posting-detector.git
cd fake-job-posting-detector
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt

# Train the model (generates models/*.pkl) — skip if models/ already has them
jupyter notebook notebook/eda_clean.ipynb

# Run the app
streamlit run streamlit_app.py
```

## Limitations

- **Dataset has an era** — scam language evolves; the model needs periodic
  retraining on fresh postings to stay effective.
- **Precision is moderate (61%)** — about 4 in 10 flagged postings are
  false alarms. Fine for a review-support tool, not safe for automatic
  rejection of postings.
- **Bag-of-words only** — TF-IDF ignores word order and context, so a
  phishing link disguised in otherwise normal-sounding prose can slip
  through undetected.
- **Screenshot upload / OCR was scoped but cut** — the original project
  spec included an OCR-based screenshot intake path; it was not built in
  this version. Posting details currently must be entered manually or via
  the paste-to-autofill heuristic, not from an uploaded image.
- **No URL scraping** — cut by design; site-specific scraping is fragile
  and breaks easily with no reliable ML payoff for the time cost.

## Next Steps
- Compare against Random Forest / XGBoost for a non-linear performance
  ceiling check
- Add a periodic retraining pipeline on freshly scraped postings
- Move from bag-of-words TF-IDF toward contextual embeddings to catch
  subtler, context-dependent scam phrasing
- Revisit the OCR screenshot-upload path

## Team — Neural Nexus
- Subhajit Maji — Team Lead
- Dipan Majumdar
- Anup Patra
- Abhishek Sharma

Guru Nanak Institute of Technology · B.Sc. Data Science · Machine Learning
and Predictive Analytics (BCT)