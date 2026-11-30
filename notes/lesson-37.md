# Lesson 37: Project 3 · Part 1: City rents — cleaning listings and building features

**Data Science from Scratch** · Module 6 · Going Further · by Ayodele Odugbile, OpenFraudLab

[▶ Watch the video](https://www.tiktok.com/@_drhola) · [📚 Course map](../README.md#-course-map)

> 👉 **First things first:** [follow @_drhola on TikTok](https://www.tiktok.com/@_drhola), then **like**, **share** and **comment** on this lesson so more people can learn with you.

## In a nutshell

Frame rent estimation as a regression problem, remove 12 duplicated listings, fill missing size and build year (and flag them), and build features such as building age. Rent per square metre is useful for exploring, but it uses the target, so keep it out of the model.

## Key ideas

- **The question:** What should this rent? — Estimate a fair monthly rent
- **The data:** 2,512 listings — Synthetic practice data, 2025
- **The target:** monthly_rent_usd — A number, not a yes or no
- **Duplicates:** drop_duplicates() — 12 repeated listings removed
- **Missing values:** Fill, then flag — Size and year built
- **New features:** Age and rent per m² — Age = 2025 − year built

## Try it yourself

A 60 square metre flat rents for $1,500 a month and a 90 square metre flat rents for $1,800. Work out the rent per square metre for each. Which one is cheaper for its size?

## Transcript

<details>
<summary>Show the full narration</summary>

Data Science from Scratch, lesson thirty-seven: project three, city rents. Cleaning the listings, and building features.

Here's the question. Given a property's size, type, location and features, what monthly rent would we expect? That can help price a listing, or spot one that looks overpriced.

Our practice dataset has two thousand five hundred and twelve synthetic rental listings from one fictional city in 2025. They're not real market prices. Each row has the neighbourhood, property type, rooms, size, features and asking rent.

The target is monthly rent in US dollars. We're predicting a number, so this is a regression problem, like lesson nineteen.

First, duplicates. Twelve listings appear twice with identical details. Drop the copies, leaving two thousand five hundred.

About a hundred and thirty sizes and sixty-six build years are blank. Fill size with the median for that property type, fill build year with the median, and add a flag column marking what was filled.

Now build features. Building age is twenty twenty-five minus the year built. Rent per square metre is great for exploring, but it's calculated from the rent, so keep it out of the model. That would be leakage.

Next lesson: part two of the project. Exploring how rents change across the city.

Follow, like, and share for more. This lesson was brought to you by Ayodele Odugbile, of OpenFraudLab.

</details>

---

[← Lesson 36](lesson-36.md) · [Lesson 38 →](lesson-38.md)
