**Group:** Ritishka Gupta (individual) · **Tracked in:** [#10](https://github.com/rgup0018/assignment-2-data3406/issues/10) (reflection) and [#9](https://github.com/rgup0018/assignment-2-data3406/issues/9) (think-aloud)

I worked as a team of one, so the Big-5 teamwork elements (Salas et al., 2005) apply differently. Below I reflect on how each one worked when the "team" was me plus my tools, my tutor and the records I kept, and where it did not work.

## Part 1: Reflections on group operation

### (1) Effectiveness of the overall planning
Planning worked at checkpoint scale: each checkpoint was delivered on time, with a matching Issue ([#2](https://github.com/rgup0018/assignment-2-data3406/issues/2), [#3](https://github.com/rgup0018/assignment-2-data3406/issues/3)) and a commit. But Issues #1–#3 were created and closed within minutes of each other ([Meeting 1](Meeting-Minutes#meeting-1-24-sep-2026)), so they *recorded* work rather than *planned* it. The final-report plan ([#4](https://github.com/rgup0018/assignment-2-data3406/issues/4)–[#11](https://github.com/rgup0018/assignment-2-data3406/issues/11)) was only written in [Meeting 3](Meeting-Minutes#meeting-3-31-oct-2026), three days before the deadline, after a gap with no commits from 13 to 31 October. That was the biggest weakness of the project; Issues with due dates created in Week 7 would have spread the work out.

### (2) Back-up behaviour
With no teammates, nobody could take over a blocked task, so back-up had to come from outside the "team". When the private repo had no wiki on the Checkpoint 1 deadline day ([Meeting 1](Meeting-Minutes#meeting-1-24-sep-2026)), I fixed it by making the repo public. When the final report had to be built in three days ([Meeting 3](Meeting-Minutes#meeting-3-31-oct-2026)), GenAI acted as back-up for drafting code ([#4](https://github.com/rgup0018/assignment-2-data3406/issues/4)). This worked, but it is fragile: if I had been ill, there was no human back-up at all.

### (3) Adaptation
Two analysis adaptations were important. After Checkpoint 1, I replaced the zero-step measure with a cadence rule (0–19 steps/min) and a first-to-last-step window, because the old measure made late-starting days look inactive ([Meeting 2](Meeting-Minutes#meeting-2-13-oct-2026), [#3](https://github.com/rgup0018/assignment-2-data3406/issues/3)). In the product notebook, an unexpected output (90 fewer long-inactive minutes, but only 70–80 more walking minutes) led to splitting inactive time into short spells and long periods, which became the main finding ([#6](https://github.com/rgup0018/assignment-2-data3406/issues/6)). I also adapted the group processes, such as these minutes, to a team of one rather than skipping them.

### (4) Mutual performance monitoring
No one else monitored my work day to day, so I built monitoring into the analysis. The new pipeline had to reproduce my Checkpoint 2 numbers exactly before any new results were trusted. The three files were checked against each other ([#4](https://github.com/rgup0018/assignment-2-data3406/issues/4)), and every threshold was varied in a sensitivity table ([#6](https://github.com/rgup0018/assignment-2-data3406/issues/6)). My [TPP10 page](https://github.com/rgup0018/assignment-2-data3406/wiki/TPP10_Ritishka_Gupta_Personal_Planning_and_Progress) asked for feedback on the 60-minute threshold, and the sensitivity analysis is my answer to it. Self-monitoring cannot catch my own blind spots, though, which is why the think-aloud below ([#9](https://github.com/rgup0018/assignment-2-data3406/issues/9)) matters.

### (5) Closed-loop communication
For a team of one, the loop is: an Issue states the task and how to tell it is done → a commit does it → the Issue is closed with a comment linking that commit → the minutes record the decision. Issues #1–#3 have no description and no closing comment, so their loops are not visible. Issues [#4](https://github.com/rgup0018/assignment-2-data3406/issues/4)–[#11](https://github.com/rgup0018/assignment-2-data3406/issues/11) have acceptance criteria and are closed with a comment linking the commit, and the decisions in [Meeting 3](Meeting-Minutes#meeting-3-31-oct-2026) link back to them.

## Part 2: Critique of the product notebook

### Literate programming: what was not done well
- The most important step, finding inactive runs, is hidden in the module ([`q1_steps.inactive_runs`](https://github.com/rgup0018/assignment-2-data3406/blob/1cd70472b907ca36cc5e17f7deda099da9af603f/q1_steps.py#L144-L176)). The notebook only calls `q1.analyse`, so a reader has to open a second file to see how "long inactive period" is computed, and no worked example is shown at that point.
- The plotting cells are long and mix styling with logic: Figure 7's cell is 54 lines and Figure 1's is 44 ([Sections 7 and 13](https://github.com/rgup0018/assignment-2-data3406/blob/1cd70472b907ca36cc5e17f7deda099da9af603f/Product%20Notebook%20-%20Q1%20Steps%20and%20Inactivity.ipynb)). Some column names from the code, such as `gap lnActiveMinutes` in [`within_person`](https://github.com/rgup0018/assignment-2-data3406/blob/1cd70472b907ca36cc5e17f7deda099da9af603f/q1_steps.py#L267-L313), reach the reader unchanged. Assumption A5 (goal days and other days are comparable) is stated but never tested, for example by checking weekends.

### Quality of the results
The main result is strong for this data. Comparing each person with themselves gives 18 of 21 people with less long inactivity on goal days (P = 0.0015). It holds for every threshold from 30 to 90 minutes and reproduces Checkpoint 2 exactly. Its weaknesses are that it rests on the 0–19 steps/min definition (only 14 of 21 people show it under a strict 0-step rule), that the sign test ignores the size of each change and treats days as independent, and that it is an association in one month of data from 21 people.

### Understandability: think-aloud

✏️ **To complete after running the think-aloud ([#9](https://github.com/rgup0018/assignment-2-data3406/issues/9)), about 300 words. Do not submit this section with invented results.**

**Protocol (prepared 31 Oct 2026).** One or two participants who have not seen the project (classmates from the Week 12 lab, or a friend). Each session takes 10–15 minutes. The participant reads Sections 1, 9–11 and 15 of the product notebook on screen and *thinks aloud*. I do not explain anything; I note where they hesitate, misread or ask questions. Tasks:

1. "From Figure 2, does person 1644430081 reach 7,000 steps on most days? How sure can we be?" (Tests the hollow vs filled dots and the interval.)
2. "From Figure 3, what usually happens to long inactive time on goal days?" (Tests the arrow direction and colours.)
3. "From Figure 4, are people inactive for less time *in total* on goal days?" (Tests the main finding; the correct answer is *no, only slightly*.)
4. "In one sentence, what is the answer to the driving question?"

**Observations** ✏️

| Task | What the participant said or did | Problem? | Change made (commit) |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |

**Key observations and what I changed** ✏️ *Write 1–2 paragraphs here.*

## Reference
Salas, E., Sims, D. E., & Burke, C. S. (2005). Is there a "Big Five" in teamwork? *Small Group Research, 36*(5), 555–599. https://doi.org/10.1177/1046496405277134
