# AI Judgment Report – Zippto Night Owl

## 1. Role of AI in This Project

AI can help business teams understand large datasets, identify patterns, summarize findings, and generate recommendations.

However, AI-generated conclusions must be checked against actual data and business rules.

## 2. What AI Can Help With

- Identifying unusual patterns in night-time orders.
- Summarizing city-wise business performance.
- Explaining differences between day and night orders.
- Highlighting possible reasons for higher refund rates.
- Suggesting areas where the business should investigate further.
- Creating clear summaries for business stakeholders.

## 3. What Must Be Verified Using Data

The following findings should be calculated and validated using Python and SQL-style data analysis rather than assumed by AI:

- Total delivered orders.
- Night-time order percentage.
- City-wise GMV and refund values.
- Day and night contribution margins.
- Night store operating costs.
- Refund rates.
- Repeat customer rates.
- Free-delivery experiment results.

## 4. Important Findings From This Analysis

- Night-time operations had a negative contribution after including fixed night-store costs.
- Night contribution after store costs was approximately **-₹6,20,445.31**.
- Night contribution per order was approximately **-₹20.99**.
- Night refund rate was **2.73%**, compared with **1.83%** during the day.
- The free-delivery experiment showed a **14.87% increase** in night orders per assigned user compared with the control group.

## 5. AI Limitations and Risks

AI should not:

- Invent missing business metrics.
- Assume correlation means causation.
- Recommend