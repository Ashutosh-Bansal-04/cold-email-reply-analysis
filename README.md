# What actually gets replies in B2B cold email?

A statistical analysis of **5,354 prospects** across two cold email campaigns I built and ran for my agency's own client acquisition. It compares ICPs, sequence steps, offers and list quality, using confidence intervals, hypothesis tests, a Bayesian comparison and power analysis.

**[Open the full notebook →](analysis.ipynb)**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-4051B5?style=flat)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat)

---

## The setup

| | Segment A | Segment B |
|---|---|---|
| **ICP** | B2B SaaS companies selling to e-commerce stores | AI receptionist agencies |
| **Prospects** | 1,574 | 3,780 |
| **Sequence** | 3 emails | 2 emails |

Both campaigns opened with the **same first email**, offering a free custom GTM plan. Each follow-up made a different offer, so every step doubles as a test.

## Key findings

![Funnel by segment](images/funnel_by_segment.png)

1. **Segment A replied 2× as often** (3.05% vs 1.51%, p = 0.0002) and had **~1.9× the positive reply rate** (1.59% vs 0.85%, p = 0.016; Bayesian P(A > B) ≈ 99%).
2. **The identical first email didn't differ significantly** between the two ICPs (1.52% vs 1.03%, p = 0.13). A's lead was built in its **follow-ups**: 51% of its replies came after email 1, against 24% for the shorter 2-step sequence.
3. **The same offer did very differently depending on who received it.** The "custom 3-email sequence" follow-up got 1.05% from Segment A and 0.39% from Segment B (Fisher exact p = 0.009).
4. **List quality shows up in bounces:** 2.9% for local-business agencies vs 1.4% for SaaS companies (p = 0.002).
5. **Wording-level A/B tests need serious volume.** Detecting a lift from 1.5% to 2.0% takes ~10,700 emails per variant, so at this scale, test big swings like ICP and offer.

![Reply rate by step](images/reply_rate_by_step.png)

## Methods

- **Wilson confidence intervals** for every rate (stable at 1–3% proportions)
- **Two-proportion z-tests** and **Fisher's exact test** for segment and step comparisons
- **Bayesian Beta-Binomial model** (flat prior, 200k posterior samples) for the probability and size of the lift
- **Power analysis** (statsmodels `NormalIndPower`) to size future A/B tests
- Weekly reply density (replies per 1,000 emails) to check stability over time

## Data

All data is aggregated: campaign-level and step-level counts plus daily totals, exported from ManyReach. **No prospect names, email addresses, companies or reply content are included.**

| File | Contents |
|---|---|
| `data/campaign_summary.csv` | Prospects, bounces, replies and positive replies per segment |
| `data/step_stats.csv` | Sends, replies and bounces per sequence step, with the offer made |
| `data/daily.csv` | Daily emails sent, first-touch emails sent and replies received |

## Limitations

- Open tracking was disabled for deliverability, so opens aren't analyzed.
- ManyReach doesn't report per-variant stats for spintax or subject lines.
- This is observational data: ICP and sequence length vary together, and the campaigns ran over different (overlapping) weeks.

## Run it

```bash
git clone https://github.com/Ashutosh-Bansal-04/cold-email-reply-analysis.git
cd cold-email-reply-analysis
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

---

Built by [Ashutosh Bansal](https://linkedin.com/in/meashutoshbansal): B.Tech CSE (Data Science), Technical Lead at a B2B outbound agency.
