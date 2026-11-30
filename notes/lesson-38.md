# Lesson 38: Project 3 · Part 2: City rents — exploring prices across the city

**Data Science from Scratch** · Module 6 · Going Further · by Ayodele Odugbile, OpenFraudLab

[▶ Watch the video](https://www.tiktok.com/@_drhola) · [📚 Course map](../README.md#-course-map)

> 👉 **First things first:** [follow @_drhola on TikTok](https://www.tiktok.com/@_drhola), then **like**, **share** and **comment** on this lesson so more people can learn with you.

## In a nutshell

Rents are right-skewed (mean about $2,056, median about $1,780), size is the strongest signal (correlation about 0.83), and rent per square metre varies most by neighbourhood (about $13 to $36), while property types are similar per square metre. These are patterns, not proof of cause.

## Key ideas

- **Skewed target:** Mean $2,056, median $1,780 — A long right tail
- **Size matters:** Correlation ≈ 0.83 — Size vs rent
- **By neighbourhood:** $13 to $36 per m² — Median rent per square metre
- **By property type:** All about $21–22 per m² — Size explains most of it
- **Transit:** Closer is pricier — $22.5 vs $19.7 per m²
- **Careful:** Pattern, not proof — Neighbourhoods differ in many ways

## Try it yourself

Write down five made-up rents: $800, $1,200, $1,500, $1,700 and $6,000. Work out the mean and the median. Which one better describes a typical rent, and why?

## Transcript

<details>
<summary>Show the full narration</summary>

Data Science from Scratch, lesson thirty-eight: project three, part two. Exploring rents across the city.

Start with the target. The mean rent is about two thousand and fifty-six dollars, but the median is about one thousand seven hundred and eighty. A few expensive homes pull the mean up. That's a right skew.

Size is the strongest signal, with a correlation of about zero point eight three. Bigger homes cost more, so we compare rent per square metre.

By neighbourhood, median rent per square metre ranges from about thirteen dollars in Airport Fringe to about thirty-six in Harbourfront. Location matters a lot.

Here's a surprise. Every property type sits around twenty-one to twenty-two dollars per square metre. Detached houses cost more mostly because they're bigger.

Transit matters a little. Within half a kilometre of transit, the median is about twenty-two fifty per square metre. Beyond two kilometres, about nineteen seventy. Furnished homes are higher too.

These are patterns, not proof of cause. Areas near transit may also have newer buildings or more shops. Next, the model looks at all the features together.

Next lesson: part three. Building a rent price model, checking its errors, and writing it up for your portfolio.

Follow, like, and share for more. This lesson was brought to you by Ayodele Odugbile, of OpenFraudLab.

</details>

---

[← Lesson 37](lesson-37.md) · [Lesson 39 →](lesson-39.md)
