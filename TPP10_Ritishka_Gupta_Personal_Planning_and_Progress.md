My work for TPP10

Assignment 2 reflection on my individual work completed and problems. I am working individually (no group), so I act as my own Tracker: each task is a GitHub Issue assigned to me, and I sign it off by closing the Issue as completed once the work is checked in.

1. Work completed
Issue #3 – Checkpoint 2: data analysis notebook for one person (Id 4558609924)

Description: A literate Jupyter notebook that answers the driving problem (Do they achieve at least 7,000 steps on most days by avoiding long periods of inactivity?) for one person, Id 4558609924. I chose this person because they were the borderline case in Checkpoint 1 (58% of days at 7,000 steps), wore the device well, and have enough days below the goal to compare with goal days. The notebook:

sets out sourced definitions as constants in one Setup cell: valid day (complete day with at least 10 hours that have steps; Tang et al., 2018), 7,000-step goal (Paluch et al., 2022), "most days" (> 50%, plus a stricter 5-of-7 reading), an inactive minute (0–19 steps; Tudor-Locke et al., 2018), and a long inactive period (at least 60 consecutive inactive minutes between the first and last step of the day)
estimates the person's own 16-hour waking window from their data, instead of the fixed 07:00–21:59 window I used in Checkpoint 1
states assumptions A1–A4 and predictions P1–P4 before the analysis, and reviews each prediction at the end
uses reusable functions (analyse_person, summarise and others) and four figures: daily steps, a minute-by-minute day timeline with long inactive periods marked, inactivity vs steps, and an hourly profile on goal and other days
tests how much the result depends on my choices (four day-validity rules and four inactivity thresholds), and checks that the code runs for all 33 people

Work done (checked in):

Notebook at commit [99c445e](https://github.com/rgup0018/assignment-2-data3406/commit/99c445ee46056a22ef807ea8c9899709f7e9bd40): [Checkpoint 2-Ritishka Gupta-Step data analysis.ipynb](https://github.com/rgup0018/assignment-2-data3406/blob/99c445ee46056a22ef807ea8c9899709f7e9bd40/Checkpoint%202-Ritishka%20Gupta-Step%20data%20analysis.ipynb)

Sign-off: [Issue #3](https://github.com/rgup0018/assignment-2-data3406/issues/3) – assigned to me and closed as completed on 13 Oct 2026.

Outcome for the overall project: this gave an answer to the driving problem for one person, and showed which definitions change the answer:

7,000 steps on most days: yes. 18 of 27 valid days (67%) reached the goal. The share is above 50% under every day-validity rule I tested (58–67%), but never reaches 5 days in 7 (71.4%).
By avoiding long inactive periods: only partly. Goal days had less time in long inactive periods (median 88 vs 144 min) and the link is negative but weak (rank correlation −0.33). 14 of 18 goal days still had a long inactive period, mostly in the evening. The clearer differences are that goal days start earlier (first step 08:15 vs 09:34) and have more walking between 08:00 and 18:00.
Insights about missing and implausible data: the valid-day rule removed 3 days (13 Apr and 8 May look like the device was put on late; 12 May is incomplete). For this person the daily file and the minute sums differ on only 3 of 29 complete days, by at most 24 steps, and no day changes goal status.
Checkpoint 1's inactivity measure was a partial dead-end: counting zero-step minutes from 07:00 made late-starting days look far more inactive than they were. With the strict zero-steps rule this person has almost no long inactive periods, because one step ends the run. This is why I switched to the 0–19 steps/min rule and to the first-to-last-step window.
Ready to scale up: the pipeline runs for all 33 people, and the link between long inactive periods and fewer steps is negative for 26 of 32 people (median −0.36), so this person's result is typical.
Issues #1 and #2 – Checkpoint 1 (completed earlier, signed off 24 Sep 2026)

Description: manual scrutiny of the three CSV files for three people, and a data exploration notebook reporting days, daily and minute step information for each.

Work done (checked in): [Manual exploration of my three people](https://github.com/rgup0018/assignment-2-data3406/wiki/_new#manual-exploration-of-my-three-people) (section above) and the notebook at commit [b633a9d](https://github.com/rgup0018/assignment-2-data3406/blob/b633a9d2d73813eae9991d1f6666bd6364b01ff2/Checkpoint%201-Ritishka%20Gupta-Step%20data%20exploration.ipynb).

Sign-off: [Issue #1](https://github.com/rgup0018/assignment-2-data3406/issues/1) and [Issue #2](https://github.com/rgup0018/assignment-2-data3406/issues/2), both closed as completed.

Outcome for the overall project: found the data problems that shaped Checkpoint 2: the files cover different dates (no minute data for 12 Apr, a partial 12 May), and 0-step days are not the only kind of non-wear. It also led me to choose Id 4558609924 as the borderline person for Checkpoint 2.

2. Problems

Technical: none blocking my work.

Conceptual data analysis:

Thresholds are my choices. There is no agreed length for a "long period of inactivity" in the Australian guidelines, so 60 minutes is my choice. The result holds at 30 and 60 minutes but almost disappears at 90 minutes (rank correlation −0.18), so I would like feedback on how to justify this threshold.
Sitting still vs not wearing the device. The data cannot tell these apart. The valid-day rule and the first-to-last-step window reduce the problem but do not remove it.
Waking window. There is no sleep data, so the estimated 16-hour window cannot wrap past midnight and assumes about 8 hours of sleep.
Small sample. One person, one month, 27 valid days and only 9 below the goal, so the medians and the correlation are uncertain, and the result is an association, not proof of cause.

Group dynamics: none – I am working individually, so there are no meeting minutes; my plan is recorded in GitHub Issues.