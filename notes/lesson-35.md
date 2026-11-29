# Lesson 35: Project 2 · Part 2: Clinic no-shows — who misses appointments, and why?

**Data Science from Scratch** · Module 6 · Going Further · by Ayodele Odugbile, OpenFraudLab

[▶ Watch the video](https://www.tiktok.com/@_drhola) · [📚 Course map](../README.md#-course-map)

> 👉 **First things first:** [follow @_drhola on TikTok](https://www.tiktok.com/@_drhola), then **like**, **share** and **comment** on this lesson so more people can learn with you.

## In a nutshell

Grouping appointments and comparing no-show rates shows that longer lead times, previous no-shows and longer distances go with more missed appointments, and reminded patients missed fewer. Rain and patient sex made little difference. Always check group sizes, and remember a pattern is not proof of cause.

## Key ideas

- **The method:** Group, then compare — No-show rate per group
- **Lead time:** Longer wait, more no-shows — 1–7 days: 25% · 30+: 56%
- **History:** Past no-shows repeat — None before: 21%
- **Distance:** Farther away, more misses — Under 5 km: 25% · 20+: 40%
- **Sms reminders:** Reminded: 25% vs 40% — Gap holds within lead times
- **Small effects:** Rain barely matters — 32% vs 30%

## Try it yourself

Make a small table of 10 imaginary appointments with two columns: lead time in days and attended (yes or no). Split them into short waits (7 days or less) and long waits, then work out the no-show rate for each group.

## Transcript

<details>
<summary>Show the full narration</summary>

Data Science from Scratch, lesson thirty-five: project two, part two. Who misses appointments, and why?

The method is the same as project one. Group the appointments by one column, then compare the no-show rate in each group. And always check how many rows are in each group.

Lead time is a strong signal. Appointments booked one to seven days ahead were missed about twenty-five percent of the time. Booked more than thirty days ahead, that rose to about fifty-six percent.

History matters too. Patients with no previous no-shows missed about twenty-one percent of appointments. Patients with three or more missed about sixty-two percent, but that's only ninety-two patients, so treat it with care.

Distance also plays a part. Patients living within five kilometres missed about twenty-five percent. Those more than twenty kilometres away missed about forty percent.

Patients who got an SMS reminder missed about twenty-five percent, compared with forty percent for those who didn't. The gap holds within each lead time group. Still, this is a pattern, not proof that the reminder caused it.

Not everything matters much. On days with rain forecast, the no-show rate was about thirty-two percent, versus thirty on other days. And men and women differed by less than two points.

Next lesson: part three. Predicting no-shows, and deciding who to remind.

Follow, like, and share for more. This lesson was brought to you by Ayodele Odugbile, of OpenFraudLab.

</details>

---

[← Lesson 34](lesson-34.md) · [Lesson 36 →](lesson-36.md)
