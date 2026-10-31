**Driving problem (Q1):** Do they achieve at least 7,000 steps on most days by avoiding long periods of inactivity?
**Author:** Ritishka Gupta · [Issue #7](https://github.com/rgup0018/assignment-2-data3406/issues/7) · numbers from the [product notebook](https://github.com/rgup0018/assignment-2-data3406/blob/1cd70472b907ca36cc5e17f7deda099da9af603f/Product%20Notebook%20-%20Q1%20Steps%20and%20Inactivity.ipynb).

## 1. Stakeholder analysis

### Stakeholder 1: the 33 people in the dataset
1. **Description:** Fitbit users recruited through Amazon Mechanical Turk in 2016 who submitted their tracker exports.
2. **Why key:** the analysis judges *their* behaviour, and they carry the privacy risk.
3. **Benefits:** they can learn *how* their good days happen. For 18 of 21 people, goal days had about 90 fewer minutes in long inactive periods, which is concrete, personal advice: "get up more often".
4. **Risks:** minute-level routines (wake time, a 15:00 walk every weekday) could help re-identify someone. A person can also be labelled "inactive" on a day when they simply did not wear the tracker.

### Stakeholder 2: health promoters and personal-informatics designers
1. **Description:** public-health practitioners and app designers who turn findings like ours into step goals and "time to move" prompts.
2. **Why key:** they act on the conclusions at scale, so errors spread to many users.
3. **Benefits:** evidence that goal days coincide with *breaking up* inactivity, not with less inactivity overall, which supports hourly movement prompts rather than "sit less" messages.
4. **Risks:** over-generalising from 33 unrepresentative volunteers over one month, or treating an association as a cause, could produce nudges that annoy people without helping them.

## 2. Data characterisation of the raw data

1. **High-level description and example.** There are three CSV files: daily totals (`Id, ActivityDay, StepTotal`), hourly totals, and minute steps stored *wide* (one row per person-hour with columns `Steps00`–`Steps59`). One row of the minute file:

   | Id | ActivityHour | Steps00–Steps30 | Steps31–Steps34 | Steps35–Steps59 |
   |---|---|---|---|---|
   | 4558609924 | 4/29/2016 3:00:00 PM | 0 (31 minutes) | 19, 13, 8, 0 | 51, 23, 33, 55, 30, 71, then about 100 per minute |

   I chose it because one row shows the distinctions the driving problem depends on: zero steps, incidental stepping (1–19 steps), and purposeful walking (about 100 steps/min).
2. **Amount of data.** There are 33 `Id`s, although the description says "thirty" users, so some people may have more than one Id. The files hold 940 person-days, 22,099 person-hours and 1,298,700 person-minutes. People have 3–31 days of minute data (median 30).
3. **Resolution.** Steps only, at day, hour and minute resolution. There is no intensity, heart-rate, sleep or wear-sensor data in these files.
4. **Accuracy.** Wrist Fitbits meet a ±3% step-count error in only about half of studies, tending to under-count in lab tests and over-count in free living (Feehan et al., 2018). Models differed between participants. Hourly totals equal the minute sums exactly, but the daily file differs from the minute sums on 143 of 887 complete days.
5. **Uncertainty and completeness.** A zero minute could be sitting or a tracker on the desk. Only 733 of 919 person-days (80%) meet my valid-day rule (complete, with at least 10 hours containing a step). There are 77 zero-step days in the daily file, the daily file's 12 May stops part-way through the day, and 4 people have fewer than 10 valid days.

## 3. Data ownership, access and privacy

1. **Description.** The participants consented to submit their data for research. It was then published on Zenodo and Kaggle under **CC0 (public domain)**, so anyone may copy and reuse it without permission. Identity is replaced by a 10-digit `Id`, but the minute-level timestamps remain.
2. **Implications.** The participants have lost control of their data: they cannot withdraw it or be asked about new uses such as ours. Pseudonymisation is weak for minute-level routines. I therefore analyse only the three supplied files, do not link them to other data or try to identify anyone, and report people only by `Id`. A person-level view like Figure 7 would be sensitive if the person were known.

## 4. How well can the data answer the driving problem?

1. **Strengths and limits.** Minute steps are well suited to finding long inactive periods, and comparing each person with themselves controls for jobs and fitness. But steps cannot separate inactivity from non-wear; the sample is small, unrepresentative and covers one month; and the result is an association. Part B also depends on defining "inactive" as 0–19 steps/min: with a strict 0-steps rule, only 14 of 21 people show the pattern.
2. **Effect on the stakeholders.**
   - **The 33 people:** a "no" verdict could reflect poor adherence rather than low activity. I therefore give 4 low-adherence people no verdict, and I mark uncertain verdicts with a 95% interval.
   - **Health promoters and designers:** the finding is a well-supported *hypothesis* for prompts that break up sitting. It should be tested in a trial before being used as advice to the public.

**Reference:** Feehan, L. M., et al. (2018). Accuracy of Fitbit devices: Systematic review and narrative syntheses of quantitative data. *JMIR mHealth and uHealth, 6*(8), e10527. https://doi.org/10.2196/10527
