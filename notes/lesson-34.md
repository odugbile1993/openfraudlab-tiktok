# Lesson 34: Project 2 · Part 1: Clinic no-shows — framing the problem and preparing the data

**Data Science from Scratch** · Module 6 · Going Further · by Ayodele Odugbile, OpenFraudLab

[▶ Watch the video](https://www.tiktok.com/@_drhola) · [📚 Course map](../README.md#-course-map)

> 👉 **First things first:** [follow @_drhola on TikTok](https://www.tiktok.com/@_drhola), then **like**, **share** and **comment** on this lesson so more people can learn with you.

## In a nutshell

Project 2 predicts appointment no-shows at booking time, using a synthetic dataset of 5,000 clinic appointments. We define the target (about 30% missed), avoid the pandas trap that reads the text "None" as missing, fill the real gaps, and build a lead-time feature.

## Key ideas

- **The question:** Will this patient attend? — Predict risk at booking
- **The data:** 5,000 appointments — Synthetic practice data, 2025
- **The target:** no_show = 1 or 0 — About 30% missed
- **A pandas trap:** "None" isn't missing — Insurance: None means no cover
- **Missing values:** Check, then fill — Distance and insurance
- **New feature:** Lead time — Appointment date − booking date

## Try it yourself

Imagine you run a clinic's front desk. Write down 5 things you know on the day an appointment is booked, and 2 things you only learn later. Explain why the later ones must not be used to predict a no-show.

## Transcript

<details>
<summary>Show the full narration</summary>

Data Science from Scratch, lesson thirty-four: project two, clinic no-shows. Framing the problem, and preparing the data.

Here's the question. When an appointment is booked, how likely is the patient to miss it? A clinic could use that answer to send extra reminders, or plan its schedule better.

Our practice dataset has five thousand synthetic outpatient appointments. Each row is one appointment, with the patient's age, department, booking date, appointment date, distance from the clinic, and their past attendance.

The target column is no show: one if the patient missed the appointment, zero if they came. About thirty percent were missed. That's less rare than fraud, but accuracy alone still won't tell the full story.

Watch out for a pandas trap. In the insurance column, the word None means the patient has no insurance. But by default, pandas reads that text as a missing value. Load the file with keep default N A set to false, so only truly empty cells count as missing.

Then check what's really missing. About a hundred distances and seventy insurance values are blank. Fill distance with the median, give insurance an unknown category, and write down what you did.

Now build a useful feature: lead time. That's the number of days between booking and the appointment itself. In this data, the median lead time is ten days.

Next lesson: part two of the project. Exploring the data, to see who misses appointments.

Follow, like, and share for more. This lesson was brought to you by Ayodele Odugbile, of OpenFraudLab.

</details>

---

[← Lesson 33](lesson-33.md) · [Lesson 35 →](lesson-35.md)
