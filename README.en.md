[한국어](README.md) | [日本語](README.ja.md) | **English**

# 🏦 Predicting Term Deposit Subscribers

Using a Portuguese bank's telemarketing data (45,211 customers, 11.7% subscription rate), I built **a model that picks out customers likely to open a term deposit** and summarized it in an executive report.

- **Goal**: find as many subscribers as possible while keeping overall accuracy at 88% or higher
- **Methods**: 11 engineered features → 7 models compared (5-fold CV) → average of XGBoost and LightGBM → 3× weight on subscribers, 55% decision threshold

## Results

| Metric (13,564 holdout customers, same period) | Random contact | First simple model | **Final model** |
|---|---|---|---|
| Recommended customers who subscribed | 11.7% | 68.1% | **53.2%** |
| Share of actual subscribers found | — | 18% | **44%** |
| Overall accuracy | — | 89.4% | **88.9%** |

- **53 of every 100** recommended customers subscribed — **4.5×** random contact (12)
- Compared with the first model, accuracy stayed about the same while the number of subscribers found rose **2.4×** (292 → 702)

## Troubleshooting

### 1. The first model had 89.4% accuracy
- **Situation**: The first simple model scored a high 89.4% accuracy.
- **Suspected cause**: With an 11.7% subscription rate, predicting "no" for everyone already gives about 88%.
- **How I checked**: Looked at recall for subscribers separately; it was missing 82% of them.
- **Result and decision**: Set a 3× weight on subscribers and a 55% threshold, which kept accuracy at 88.9% while raising subscribers found from 292 to 702 (2.4×). The threshold was chosen with cross-validation on the training data, not on the final test set.
- **Lesson**: On imbalanced data, accuracy is the biggest trap.

### 2. Same-period validation showed 4.5× efficiency
- **Situation**: On a randomly held-out set, recommended customers subscribed at 4.5× the rate of random contact.
- **Suspected cause**: In practice the next campaign is predicted from past campaigns, which a same-period split does not reflect.
- **How I checked**: Trained on May 2008 – April 2009, predicted the later period, and set the threshold using past data only.
- **Result and decision**: Efficiency fell to 2.0× and AUC from 0.80 to 0.69, because subscription rates shifted from 5% to 17% to 52% over time. I revised the conclusion to "in production, the model needs regular retraining on recent data."
- **Lesson**: A conclusion you can actually use is worth more than a good number.

### 3. There were 16 completely identical rows
- **Situation**: The data check found 16 rows with every value identical.
- **Suspected cause**: They could be entry errors, or different customers with the same attributes.
- **How I checked**: Checked whether dropping them would change the fixed train/test split.
- **Result and decision**: Confirmed that it would, and kept them since 16 of 45,211 rows have little effect on the conclusions.
- **Lesson**: Don't drop data mechanically; check the impact first.

**Other decisions**: Information only known after the call, such as call duration (`duration`), was not used (it had also been removed from the provided data). In the executive report, I wrote "53 of 100 recommended customers subscribed, vs 12 at random" instead of "F1 0.48," and stated the scope of those numbers.

> Related code: section 4-0 (data checks) and the time-based validation in `notebooks/bank_marketing.ipynb`

## Key findings

| Customer attribute | Subscription rate |
|---|---|
| Subscribed in the previous campaign | 64.7% |
| Over 60 / 25 or younger | 42.3% / 24.0% |
| Contacted in March, September, October, December | 40–50% (May, the busiest month, was 6.7%) |
| Contacted more than 11 times in this campaign | 3.9% (repeated calls backfire) |

## Contents

```
notebooks/bank_marketing.ipynb   EDA → features → model comparison → threshold → time-based validation
docs/report.pdf                  executive report (7 pages, Korean)
```
