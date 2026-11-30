# Lesson 39: Project 3 · Part 3: City rents — a price model, error analysis and portfolio write-up

**Data Science from Scratch** · Module 6 · Going Further · by Ayodele Odugbile, OpenFraudLab

[▶ Watch the video](https://www.tiktok.com/@_drhola) · [📚 Course map](../README.md#-course-map)

> 👉 **First things first:** [follow @_drhola on TikTok](https://www.tiktok.com/@_drhola), then **like**, **share** and **comment** on this lesson so more people can learn with you.

## In a nutshell

Split listings by time, compare a simple baseline (median rent by property type, about $605 average miss) with a linear regression on log rent (about $266 average miss, median miss about 11%). Then check where the model misses most and write up the question, data, results and limits for your portfolio.

## Key ideas

- **Split by time:** Train Jan–Jul, test Aug+ — Past → future
- **The baseline:** MAE ≈ $605 — Median rent by property type
- **The model:** Regression on log(rent) — Handles the skew
- **How close?:** Typical miss ≈ 11% — About 79% within 20%
- **Error analysis:** Big houses, big misses — Studios: biggest % error
- **Write it up:** Question, data, result — Plus limits and next steps

## Try it yourself

A model predicts rents of $1,000, $2,000 and $3,000 for homes that actually rent for $1,100, $1,800 and $3,300. Work out each absolute error and the mean absolute error (MAE).

## Transcript

<details>
<summary>Show the full narration</summary>

Data Science from Scratch, lesson thirty-nine: project three, part three. A rent price model, error analysis, and a portfolio write-up.

Split by time again. Train on January to July, about two thousand listings, and test on August and September, about five hundred. Fill missing values using the training data only.

First, a simple baseline: predict the median rent for each property type. Its mean absolute error, the average miss, is about six hundred and five dollars.

Now a linear regression on all the features. Rent is skewed, so we predict the log of the rent, then convert back. The average miss drops to about two hundred and sixty-six dollars.

The median miss is about eleven percent of the rent, and about seventy-nine percent of predictions land within twenty percent.

Where does it miss? The biggest dollar errors are on large detached houses, and studios have the biggest percentage errors. That shows where to improve, or trust the model less.

Finally, write it up for your portfolio: the question, the data and cleaning, the baseline and model error, where it struggles, and a clear note that the data is synthetic.

That completes our three portfolio projects. Next lesson, we start a new module of Data Science from Scratch.

Follow, like, and share for more. This lesson was brought to you by Ayodele Odugbile, of OpenFraudLab.

</details>

---

[← Lesson 38](lesson-38.md)
