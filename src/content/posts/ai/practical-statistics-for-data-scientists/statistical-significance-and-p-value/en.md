---
title: ":psds: Statistical Significance and p-Values"
date: 2026-11-24T13:52:00+09:00
description: "Covers what a p-value actually means, the difference between statistical and practical significance, Type I and Type II errors, multiple testing and alpha inflation, and what degrees of freedom mean in data science."
tags: [AI, Statistics, StatisticalSignificance, PValue, TypeIError, MultipleTesting, DegreesOfFreedom]
draft: false
---
Statistical significance is how statisticians judge whether the result of their experiment (or of a study on existing data) happened by chance, or whether it is so extreme that it could not have happened by chance. In other words, <u>**if an experimental result lies outside the range of variability that chance alone could produce**</u>, we can say it is <u>**statistically significant**</u>.

## 1. p-value and statistical significance

What we usually want a p-value to convey is said to be <em><u>**“the probability that the result arose from chance.”**</u></em> What a p-value actually represents, however, is said to be <em><u>**“given a random model, the probability of a result more extreme than the observed result.”**</u></em> The difference may look subtle, but this is the truth. A significant p-value does not, as we might hope, immediately become ‘evidence’ that my hypothesis is significant. In fact, a statement from the American Statistical Association stressed the following six principles to researchers and journal editors.

1. p-values can indicate how incompatible the data are with a specified statistical model.
2. p-values do not measure the probability that the research hypothesis is true, or the probability that the data were produced by random chance alone.
3. Scientific conclusions and business or policy decisions should not be based on whether a p-value passes a specific threshold.
4. Proper inference requires full reporting and transparency.
5. A p-value, or statistical significance, does not measure the size of an effect or the importance of a result.
6. By itself, a p-value does not provide a good measure of evidence regarding a model or hypothesis.

### Practical significance

A result being <u>**statistically significant**</u> does not mean it is <u>**practically significant**</u>. Even a small difference with no practical meaning can come out as statistically significant if the sample is large enough. The larger the sample, the more a small, meaningless effect can look big enough that it cannot be put down to chance. <u>**A result that is inherently unimportant does not magically become important just because it is not due to chance.**</u>

## 2. Type I and Type II errors

Two types of error can occur when assessing statistical significance.

- Type I error: an effect actually happened by chance, but you <u>**wrongly conclude it is real**</u>
- Type II error: an effect is actually real, but you <u>**wrongly conclude it happened by chance**</u>

In practice, a Type II error is said to be less an error than a judgment that the sample size is too small to detect the effect. <u>**When a p-value falls short of statistical significance, what it really means is that the effect has not been proven yet**</u>.

The basic function of significance testing (hypothesis testing) is <u>**to keep us from being fooled by events that just happened by chance**</u>. That is why hypotheses are usually designed to minimize Type I error.

#### What p-values mean to data scientists

Data scientists do not measure p-values in order to publish papers in scientific journals. For data scientists, a p-value is just a metric to use when they want to know whether the result of an interesting and useful model falls within the range of ordinary random variation. p-values should not be used as the tool that drives decisions in every experiment. A p-value is just one piece of information relevant to a decision.

## 3. Multiple testing

In statistics there is a saying: ‘Torture the data long enough, and it will confess to anything.’ If you look at data from enough angles and ask enough questions, you will almost always end up with a statistically significant result. In other words, there is always a chance of making a <u>**Type I error**</u>.

Suppose you test 20 randomly generated predictors one by one. At a 0.05 significance level, the probability of correctly testing a result as non-significant is 0.95, so the probability that all 20 tests correctly come out non-significant is $0.95 \times 0.95 \times0.95 \times0.95 \times ... = 0.95^{20} = 0.36$. The probability that at least one predictor tests as significant is the rest of that probability, that is, $1-0.36=0.64$. This is called <u>**alpha inflation**</u>.

This problem is related to <u>**overfitting**</u>, where ‘the model learns even the noise.’ The more variables you add, or the more models you use, the greater the probability that something shows up as ‘significant’ by chance. In supervised learning, a common way to prevent this is to use a <u>**holdout set**</u> and evaluate the model on data it has not seen before.

In statistics, this is compensated for through <u>**‘adjustment procedures’**</u>, which set a stricter bar for statistical significance than you would usually use for a single hypothesis test; a common approach is <u>**‘dividing the significance level according to the number of tests’**</u>.

- Bonferroni adjustment
- Tukey's HSD: Honest Significant Difference

For data scientists, these adjustment procedures for statistical tests are said to be built for cases too specific for general use, which makes them hard to adapt to a given problem. So the following conclusions are offered.

- For predictive modeling, cross-validation and the use of holdout samples lower the risk of building a flawed model that makes something that actually happened by chance look valid (i.e., a Type I error).
- When there is no pre-labeled holdout sample, you have to rely on the following.
  - Keep in mind that the more you use and manipulate the data, the bigger the role chance can play.
  - Use resampling and simulation results to build a baseline for a random model and compare the observed results against it.

## 4. Degrees of freedom

Does the traditional degrees-of-freedom (n-1) calculation really matter in data science? At least as far as significance testing is concerned, it does not.

- First, formal statistical tests are used very rarely in data science.
- Second, data sizes are usually large enough that whether the denominator is n or n-1 makes almost no difference to a data scientist. (As n grows, the bias that can arise from using n in the denominator disappears.)

There is, however, one area where it is relevant: using factor (categorical) variables in regression. For example, consider the variable ‘day of the week.’ There are 7 days in a week, but there are 6 degrees of freedom in specifying the day. For example, a day that is not Monday through Saturday must be Sunday. So if you include Monday\~Saturday indicators <u>**and at the same time**</u> include Sunday as well, the regression will fail because of <u>**multicollinearity**</u>.
