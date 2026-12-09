<img src="images/wv-wordmark.png" alt="World Vision" height="70">

# World Vision Australia: which one-off donors should we call first?

**Deakin MIS779 Decision Analytics industry capstone · Jul to Sep 2026 · Data Analyst in a team of 5**
**Client:** World Vision Australia, Analytics, Insights & Marketing Technology team

> **My Deakin capstone work for World Vision Australia. This is not an official World Vision page.** The World Vision name and logo belong to World Vision.

> [!IMPORTANT]
> 🔒 **Non-disclosure agreement**
> This project was completed under a non-disclosure agreement with World Vision Australia. Only aggregate results are shown; no supporter-level data, code or client materials are published.

**In one line:** we turned an open brief ("convert more one-off donors into ongoing supporters") into a **daily ranked call list**. Calling the top 10% of that list reached **40.64% of the supporters who went on to convert**, about **4x better than calling at random**.

![Model ranking vs random calling](images/wva-capture.png)

## The business problem
World Vision Australia relies on supporters who give every month (for example through child sponsorship). Most supporters only ever give once, and finding a new donor costs **5 to 7 times more** than keeping an existing one.

But conversion is rare. In the test period only **0.47 in every 1,000** eligible supporters started an ongoing commitment within 30 days. A small outbound team can't call everyone, so calling at random wastes most of its time.

After two briefings with the client, we narrowed the brief down to one daily decision:

> **Who doesn't have an ongoing commitment yet, can be contacted today, and should be called first?**

## My role
- **Wrote the client brief (Part A).** I framed the problem as **customer lifetime value**: roughly 80% of first-time donors never give again, so keeping supporters is worth more than finding new ones. This drew on my key account management experience at Alibaba Group.
- **Led the descriptive, demographic and communication-engagement analysis (Parts B and C)** in Python and Power BI. Age was missing for over half of records and a few donors gave a large share of the money, so I used **medians and recency bands** (built in Power Query) and stated the data limits up front.
- **Found the communication signal.** My engagement analysis showed conversion was much higher where communication was recorded. Adding communication history became the model's most important input.
- **Co-wrote the hypotheses, the final report and the 7-minute client presentation.**
- The predictive model was built **as a team**.

## Approach
1. **Linked four confidential datasets** on a pseudonymised supporter ID: 1.69M one-off donations, 966K communications, 52K ongoing commitments and 60K supporter profiles.
2. **Built 1.58M "point-in-time" snapshots.** Each row shows only what was known about a supporter on that day, so the model can't cheat by seeing the future (no data leakage).
3. **Trained on 2020 to 2024 and tested on 2025**, a later period the model had never seen.
4. **Judged models by how many real converters they find, not by accuracy.** With conversion this rare, a model that predicts "no" for everyone is 99.95% accurate and useless. So we measured **capture, lift and ROC AUC**.
5. **Compared every model against a simple rule** ("call the most recent donors first"), so the model had to earn its place.

## Four hypotheses, one recommendation
| # | Hypothesis | What we found |
|---|---|---|
| H1 | Ongoing supporters are worth more | ✅ Mean recorded giving **$2,291 vs $318** (7.2x) for supporters who joined 2020 to 2025. Still **6x** after adjusting for join year. |
| H2 | One-off giving history predicts conversion | ✅ A donation-history-only model reached ROC AUC **0.686** and found **27.85%** of converters in its top 10%. |
| H3 | Communication history adds information | ✅ Adding communication history lifted top-10% capture from **27.85% to 36.53%** (ROC AUC 0.686 → 0.723). Odds ratio **2.27** after controls. This is an association, not proof that contact causes conversion. |
| H4 | Some supporters should be called first | ✅ The full team model found **40.64%** of converters in the top 10% and **54.34%** in the top 20% (ROC AUC **0.732**). |

![Ongoing supporters give about 7x more](images/wva-value.png)

![Ranking methods compared](images/wva-methods.png)

### Where the opportunity sits
Among repeat donors (3+ gifts, no ongoing commitment), **56% had received one communication or fewer**. Many of WVA's most engaged one-off givers had barely been asked.

## Recommendations
1. **One controlled daily contact queue.** Rank eligible supporters every day and call from the top down to capacity, respecting do-not-contact rules and cooldowns.
2. **A small randomised pilot.** High-ranked supporters may convert anyway, so randomly hold back the extra call from some of them. That shows whether the call itself creates new ongoing supporters.
3. **Separate model metrics from business success.** Judge the pilot on extra ongoing sign-ups, contact cost and supporter feedback, not on AUC.
4. **Refresh rankings regularly** and retrain only when enough new outcomes have matured.

## Ethics and data handling
- Signed an NDA. Data stayed on approved devices, and only pseudonymised IDs were used.
- No individual records appear in any report or on this page.
- We left current demographics (age, location) out of the model. They would leak present-day information into the past, and they would mean ranking people by who they are rather than what they did.
- Communication records show that a message was **sent**, not that it was read, so we were careful not to claim that contact causes conversion.

## What I learned
- On rare outcomes, **capture and lift matter more than accuracy**, and a simple rule is a strong benchmark.
- **Precise wording builds trust.** "The top 10% captured 40.64% of observed converters" is more defensible than "4x more conversions" for a client accountable for donor money.
- The hardest part of analytics isn't the model. It's turning an open brief into **one measurable, ethical business decision**.

## Tools
Python (pandas, scikit-learn, XGBoost) · Power BI · Power Query · RapidMiner · Excel · PowerPoint

## Photos
![Working through the analysis with my team](images/team-working-session.jpg)
*Working through the analysis with my team during a capstone session*

![Presenting to the client](images/presenting-to-client.jpg)
*Presenting our final recommendations to World Vision*
