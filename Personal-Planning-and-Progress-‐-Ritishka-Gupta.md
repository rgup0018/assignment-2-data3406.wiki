# Assignment 2 - Individual Checkpoint 1.

**Name:** Ritishka Gupta
**Group ID:** Individual 
**Driving problem:** Q1 – *Do they achieve at least 7,000 steps on most days by avoiding long periods of inactivity?*

**Overview of the work agreed for this checkpoint:** I am working individually, so I chose three people to explore: a high (Id 8877689391), a middle (Id 4558609924) and a low (Id 2320127002) average stepper, all with 31 days of data and no 0-step days. For each person I manually scrutinised the three supplied CSV files and then wrote a literate Jupyter notebook that reports the number of days, daily step count information and minute step count information, and relates the findings to the driving problem.

---

## Notebook

**Link (specific commit):** [Checkpoint 1-Ritishka Gupta-Step data exploration.ipynb](https://github.com/rgup0018/assignment-2-data3406/blob/b633a9d2d73813eae9991d1f6666bd6364b01ff2/Checkpoint%201-Ritishka%20Gupta-Step%20data%20exploration.ipynb)

**Description:** loads `dailySteps_merged.csv`, `hourlySteps_merged.csv` and `minuteStepsWide_merged.csv`, checks data quality (missing values, duplicates, negative values, date ranges), reshapes the wide minute file into one row per minute, and uses reusable functions to report, for each of the three people, (1) the number of days of data, (2) daily step count information and (3) minute step count information. It finishes by comparing the longest waking inactive period on goal and non-goal days and states what I learnt and how it relates to the driving problem.

---

## GitHub Issues

- [#1 Checkpoint 1: manual scrutiny of the three people's data](https://github.com/rgup0018/assignment-2-data3406/issues/1)
- [#2 Checkpoint 1: data exploration notebook for three people](https://github.com/rgup0018/assignment-2-data3406/issues/2)

---

## Manual exploration of my three people

**Initial assumptions**
- `Id` identifies the same person in all three files, and each person has about 31 days of data.
- A daily total of 0 means the device was not worn.
- The daily total equals the sum of that day's hourly and minute steps.
- Each row of the minute file is one hour, with 60 minute columns.

**Steps I took and how my assumptions shaped them**
- Opened each CSV in Excel and read the headers and first rows to confirm the columns (`Id`, `ActivityDay`/`ActivityHour`, `StepTotal`, `Steps00`–`Steps59`).
- Sorted and filtered by `Id` to count each person's rows and pick three people with 31 days and no 0-step days (because I assumed 0-step days are non-wear, which would distort the comparison).
- Scrolled to the first and last dates of each file for my three people to check the date range.
- Summed a few rows of the minute file for one day and compared the result with the daily file, to test whether the files agree.
- Looked through the minute columns for long blocks of zeros during the day, since this relates to "long periods of inactivity".

**What I learnt, and whether it confirmed my assumptions**
- all three have 31 days in the daily file, and the minute file has 60 minute columns per hour.
- the files cover different dates. The minute file starts on 13 Apr (so 12 Apr has no minute data) and runs to 13 May, and the daily file's 12 May is a partial day.
- Partly confirmed: daily totals usually match the minute sums, but are often a few steps higher.
- 0-step days are not the only non-wear. Id 2320127002 has a day (01 May, 772 steps) with zeros across the whole day, which suggests partial wear.
- Most minutes are 0, even for the most active person, and there are long zero blocks during the day for the low-activity person.

---

## Summary of my allocated work

| Task | Status | Comment |
|---|---|---|
| Choose driving problem and three people | complete | Q1; Ids 8877689391, 4558609924, 2320127002 |
| Manual scrutiny of the three CSV files | complete | see section above |
| Data exploration notebook (literate programming) | complete | link above |
| Report (1) days, (2) daily and (3) minute step info for each person | complete | via reusable functions, no repeated code |
| Final statement relating the findings to the driving problem | complete | last section of notebook |
| Create GitHub repo, Issues and this wiki page | complete | 
