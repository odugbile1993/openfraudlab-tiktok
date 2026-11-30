# Lesson 36: Project 2 · Part 3: Clinic no-shows — predicting no-shows and targeting reminders

**Data Science from Scratch** · Module 6 · Going Further · by Ayodele Odugbile, OpenFraudLab

[▶ Watch the video](https://www.tiktok.com/@_drhola) · [📚 Course map](../README.md#-course-map)

> 👉 **First things first:** [follow @_drhola on TikTok](https://www.tiktok.com/@_drhola), then **like**, **share** and **comment** on this lesson so more people can learn with you.

## In a nutshell

Split by time, fit a logistic regression to get no-show probabilities, and check it with AUC (about 0.75 on the test months, versus 0.66 for past no-shows alone). Then target reminders at the riskiest patients, set the cut-off by staff capacity, test whether calls help, and use scores to support patients, never to refuse care.

## Key ideas

- **Split by time:** Train Jan–Sep, test Oct+ — Past → future
- **The model:** Logistic regression — A no-show probability
- **How good?:** AUC ≈ 0.75 — Past no-shows alone: 0.66
- **Target reminders:** Call the riskiest 30% — Over half of all no-shows
- **The trade-off:** Calls cost staff time — Set the cut-off by capacity
- **Be careful:** Support, don't punish — Never refuse care by score

## Try it yourself

Out of 100 appointments, a model's riskiest 30 include 17 people who would miss, and the other 70 include 13 who would miss. If staff call the riskiest 30, what share of all no-shows do they reach? What share would 30 random calls reach on average?

## Transcript

<details>
<summary>Show the full narration</summary>

Data Science from Scratch, lesson thirty-six: project two, part three. Predicting no-shows, and targeting reminders.

First, split by time. Train on appointments from January to September 2025, and test on October onwards. That's about three thousand eight hundred appointments to learn from, and about eleven hundred to test on.

We use logistic regression again. It combines lead time, past no-shows, distance, reminders and the other columns into a probability that each patient misses their appointment.

On the test months, the model scored an AUC of about zero point seven five. A simple rule using only past no-shows scored about zero point six six. So combining features helps.

Now turn scores into action. The riskiest thirty percent of test appointments held about fifty-five percent of all the no-shows. So a reminder call to that group reaches far more likely no-shows than calling at random.

Calls take staff time, so the cut-off depends on how many calls the clinic can make. And the model tells you who is likely to miss, not whether a call will help. To find out, test it: call some high-risk patients, not others, and compare.

One more rule. Use predictions to help patients attend, never to refuse or delay their care. And check the model's errors across groups, like we did in lesson twenty-nine.

Next lesson, we start project three: city rents. Cleaning the listings, and building features.

Follow, like, and share for more. This lesson was brought to you by Ayodele Odugbile, of OpenFraudLab.

</details>

---

[← Lesson 35](lesson-35.md) · [Lesson 37 →](lesson-37.md)
