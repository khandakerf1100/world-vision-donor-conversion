# World Vision Australia: which one-off donors should we call first?

**Deakin MIS779 industry capstone · Jul to Sep 2026 · Data Analyst in a team of 5**

> 🔒 **This project was done under a non-disclosure agreement.** This page shares my role, the approach and **aggregate results only**. No data, code, slides or client files are included.

![Model ranking vs random calling](images/wva-capture.png)

## The problem
World Vision Australia wanted to turn more **one-off donors into ongoing (monthly) supporters**. Conversion is rare: about **0.47 in every 1,000** eligible supporters each period. So calling everyone wastes the contact centre's time. Together with the client we narrowed the brief to one daily decision: **who should the contact centre call first?**

## My role
- **Wrote the client brief.** I framed it as a customer-lifetime-value problem: finding a new donor costs 5 to 7 times more than keeping one.
- **Led the descriptive, demographic and communication-engagement analysis** in Python and Power BI. Gifts were heavily skewed and age was missing for over half of records, so I used medians and recency bands instead of averages.
- **Found the model's strongest signal:** a supporter's communication history (see below).
- The predictive model itself was built **as a team**.

## Approach (team)
1. Linked four confidential datasets: 1.69M donations, 966K communications, 52K commitments and 60K supporters.
2. Built 1.58M "point-in-time" snapshots so the model only used information available on each day (no data leakage).
3. Trained an **XGBoost** ranking model and tested it on a **later time period** than it was trained on.

## Results
| Measure | Result |
|---|---|
| Converters reached by calling the **top 10%** of the ranking | **40.64%** (4.06x better than random) |
| Converters reached by calling the **top 20%** | **54.34%** |
| Ranking quality (ROC AUC) | 0.732 |
| Average giving, ongoing vs one-off supporters | **$2,291 vs $318** (about 7x) |
| Repeat donors who received one communication or fewer | 56% |

![Effect of adding communication history](images/wva-comm-lift.png)

**My engagement finding:** adding communication history lifted top-10% capture from **27.85% to 36.53%** in testing, and it became the model's strongest signal.

## Recommendation
- Give the contact centre a **daily ranked call list**.
- Start with a **randomised pilot** that respects do-not-contact rules, to prove cause and effect before rolling out.

## Tools
Python · pandas · scikit-learn · XGBoost · Power BI · Power Query · Excel

![Presenting to the client](images/presenting-to-client.jpg)
