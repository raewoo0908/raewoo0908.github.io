---
title: ":psds: Comparing Statistics Across Multiple Groups"
date: 2026-11-29T22:37:00+09:00
description: "Goes beyond A/B testing to analysis of variance (ANOVA) for comparing the means of several groups — the pitfall of pairwise comparisons, permutation-test ANOVA, from variance decomposition to the F-statistic and p-value, and two-way ANOVA."
tags: [AI, Statistics, ANOVA, FStatistic, PermutationTest, MultipleTesting, PValue]
draft: false
---
## 1. Analysis of Variance

Suppose that instead of an A/B test, we want to compare several groups — say, groups A/B/C/D. The procedure for testing for statistically significant differences among <u>**multiple groups**</u> like this is called <u>**analysis of variance**</u>, or <u>**ANOVA**</u> for short.

| Term | Meaning | Example |
| --- | --- | --- |
| **Sum of Squares (SS)** | The sum of the squared distances of each observation from a reference point (the mean). It measures the size of the **total variation**. | Looking at the math scores of three classes, squaring the difference between each student's score and the overall mean and adding them up gives you the SS. |
| **Mean Square (MS)** | The sum of squares (SS) divided by the degrees of freedom (df).<br />The sum of squares (SS) always grows as the number of data points (the sample size) grows. So we divide by the degrees of freedom to remove the effect of sample size and compare fairly using the <strong>average amount of variation per degree of freedom (a variance estimate)</strong>. |  |
| **Variance Decomposition** | The process of splitting the total variation in the data (its variance or sum of squares) into components by source. <br />It is usually split into <strong>between-group variation (the treatment effect)</strong> and <strong>within-group variation (error)</strong>. | It means splitting the differences in the three classes' scores into "variation caused by differences in how each class was taught" and "variation caused by individual differences among students in the same class." |
| **Omnibus Test** | An overall test that first checks, by bundling several groups or factors together, "Is there a difference in at least one group?" (The F-test of ANOVA is the classic example.) | Test in one go whether the mean click-through rates of three ads A, B, and C are all equal, checking first only whether a difference is likely to exist. |
| **F-statistic** | The ratio of the <strong>between-group mean square (MSG)</strong> to the <strong>within-group mean square (MSE)</strong>. <br />It shows how large the group differences are relative to the error. | If the between-group mean square is 40 and the within-group mean square is 10, the **F-statistic is 4.0**. The larger the value, the more likely the differences between groups are bigger than chance. |
| **Pairwise Comparison (post hoc comparison)** | After the omnibus test confirms a significant difference, **a method of comparing groups two at a time to find which groups specifically differ**. (Tukey and Bonferroni tests are commonly used.) | After finding that the three ads' click-through rates differ, compare **A vs B**, **A vs C**, and **B vs C** individually to find which ad actually performs better. |

### 1.1. Which of Four Web Page Versions Is Best?

Suppose our product design team prepared four versions of our company's landing page and ran an experiment to see which version increases user stickiness. The four pages are switched at random, and each web visitor is randomly directed to one of them. As a result, a total of five users visited each page, and suppose the results were as follows.

| Category | Version 1 | Version 2 | Version 3 | Version 4 |
| --- | --- | --- | --- | --- |
| Session time (sec) | 164 | 178 | 175 | 155 |
|  | 172 | 191 | 193 | 166 |
|  | 177 | 182 | 171 | 164 |
|  | 156 | 185 | 163 | 170 |
|  | 195 | 177 | 176 | 168 |
| Average (sec) | 172.8 | 182.6 | 175.6 | 164.6 |
| Grand Average (sec) |  |  |  | 173.9 |

> 📌 **Limitations of web tests**
>
> In web tests like this, we <u>**cannot fully implement a traditional random sampling design**</u>, in which visitors are selected at random from some large population. We don't choose the visitors — they become subjects only when they come to us.
>
> With this setup, there can be biases related to <u>**time of visit, day of the week, season, internet connection, and the device used**</u>. So when reviewing the experiment's results, these factors need to be considered together.

![Box plot of session time for each of the four page versions](./image/four-pages-session-time-boxplot.png)

Looking at the box plot alone, the four versions seem to differ. But do they really? How can we prove it? The table above only tells us the <u>**differences in mean between versions**</u>. So should we just compare the means of the four versions like this?

- Version 1 vs Version 2
- Version 1 vs Version 3
- Version 1 vs Version 4
- Version 2 vs Version 3
- Version 2 vs Version 4
- Version 3 vs Version 4

Unfortunately, the more pairwise comparisons we make, the more likely we are to be fooled by something that happened by chance.

> 🤔 **Why is that?**
>
> The key point is that <u>**each individual test has a certain probability of being wrong, and as the number of tests grows, those probabilities pile up**</u>.
>
> Testing at a significance level of $\alpha = 0.05$ means that <strong>"even when there is actually no difference (even when the null hypothesis is true), we may wrongly conclude 'there is a significant difference' with 5% probability."</strong> In other words, if we run the test only once, the probability of a Type I error (false positive) is a small 5%.
>
> Assume the four versions don't differ (the null hypothesis), and run 6 pairwise comparisons, each at $\alpha = 0.05$.
>
> - Probability of not being fooled in one comparison: $0.95$
> - Probability of not being fooled in all 6: $0.95^6 ≈ 0.735$
> - **Probability of being fooled at least once in 6: $1 − 0.95^6 ≈ 26.5\%$**
>
> Generalizing, we get the following.
>
> $$
> P(\text{at least one false positive}) = 1 - (1-\alpha)^k
> $$
>
> | Number of comparisons k | Probability of being fooled at least once |
> | --- | --- |
> | 1 | 5% |
> | 6 (4 pages) | about 26% |
> | 20 | about 64% |
> | 45 (10 groups) | about 90% |
>
> As the number of groups being compared grows, the number of pairs (${}_nC_2$) grows much faster. So even with only a few more groups, <u>**it becomes almost certain that "something, somewhere, will come out significant"**</u>.
>
> This phenomenon is like buying lottery tickets. It's hard to win with one ticket, but buy a lot of them and one of them will probably hit. But that one ticket won <u>**not "because the number was special" but "because you bought so many"**</u>.

Then what if we ask just <u>**one question: "Is there no difference among the four versions?"**</u> The hypothesis test that answers this question is called an <u>**omnibus test**</u>. And <u>**ANOVA**</u> is the specific statistical procedure used for this test.

### 1.2. Resampling (Permutation Test) ANOVA

In this case, the permutation test procedure can be summarized as follows.

> 📌 **Permutation test steps**
>
> 1. Combine all the data in a single box.
> 2. Shuffle and draw four resamples of five values each.
> 3. Record the mean of each group.
> 4. Record the variance among the four group means.
> 5. Repeat steps 2\~4 many times (e.g., 1,000 times).

In the permutation test, what percentage of all the repetitions produce <u>**shuffled, fake data whose variance is greater than the actually observed variance**</u>? That proportion is exactly the <u>**p-value**</u>.

> 🤔 **What is a p-value?**
>
> A p-value is <u>**"the probability, assuming there is no difference at all (the null hypothesis is true), that pure chance alone produces a result as extreme as the one we observed, or more extreme"**</u>.
>
> - A **small** p-value → chance alone almost never produces a result like this → "it's probably a real difference, not chance"
> - A **large** p-value → this result could easily arise by chance → "there's not enough evidence to say there is a difference"

Now let's walk through the permutation test steps above again.

1. **Compute the "observed variance" from the actual data**

   Computing the mean of each version gives 172.8, 182.6, 175.6, and 164.6, as in the table above. The variance of these four means is **about 55.43**, a single number expressing how spread out the version means are.

2. **Simulate "What if the version doesn't matter?"**

   If the four versions were truly identical, it shouldn't matter which session time is attached to which page. So we put the 20 values in a box, shuffle them, split them back into 4 groups of 5, and recompute the variance of the means. We treat the resulting variance as one instance of **"the variance that chance alone can produce."**

3. **Repeat this thousands of times**

   This gives us thousands of <strong>"variances that arise by chance when there is no difference."</strong>

4. **Count what percentage exceed the observed value → p-value**

   The proportion of those thousands that exceed 55.43 is the p-value. The result is **0.09278**, meaning about 9.3% of the shuffled results were spread out more than the actual data.

In other words, we can interpret the result as <u>**"Even if the four pages were actually identical, there's about a 9.3% probability that pure chance alone would spread the means this far (or farther),"**</u> and since 9.3% is greater than the 5% threshold (significance level $\alpha = 0.05$), we can conclude that "the differences among the four pages could have occurred by chance" — that is, they are <u>**not statistically significant**</u>. The differences looked fairly large in the box plot above, but with only 5 samples per page, differences of this size could easily arise by chance.

```py
# ① Observed variance: mean per page → variance of those means
observed_variance = four_sessions.groupby('Page').mean().var().iloc[0]

# ② Shuffle once and compute the variance
def perm_test(df):
    df = df.copy()
    df['Time'] = np.random.permutation(df['Time'].values)  # keep the page labels, shuffle only the times
    return df.groupby('Page').mean().var().iloc[0]

# ③ Repeat 3000 times
perm_variance = [perm_test(four_sessions) for _ in range(3000)]

# ④ Proportion greater than the observed value = p-value
print('Pr(Prob)', np.mean([var > observed_variance for var in perm_variance]))
```

### 1.3. F-Statistic-Based ANOVA

Just as we could use a t-test instead of a permutation test to compare the means of two groups, there is also an ANOVA test based on the <u>**F-statistic**</u>. Let's bring back the table we saw above.

| Category | Version 1 | Version 2 | Version 3 | Version 4 |
| --- | --- | --- | --- | --- |
| Session time (sec) | 164 | 178 | 175 | 155 |
|  | 172 | 191 | 193 | 166 |
|  | 177 | 182 | 171 | 164 |
|  | 156 | 185 | 163 | 170 |
|  | 195 | 177 | 176 | 168 |
| Average (sec) | 172.8 | 182.6 | 175.6 | 164.6 |
| Grand Average (sec) |  |  |  | 173.9 |

What we want to know here is <u>**"Does the time people stay really differ by page?"**</u> Is it enough to look only at the differences in the means?

Looking only at the means, Version 2 (182.6 sec) seems best and Version 4 (164.6 sec) seems worst.

If you flip a coin 10 times, you could easily get 7 heads. Just because that happens, we don't say the coin is bent. Likewise, <u>**Version 2 may simply have happened to get more unhurried visitors**</u>. In fact, even within Version 1, individual differences are large, ranging from a minimum of 156 sec to a maximum of 195 sec.

So we need to rephrase the question like this: <u>**"Is a difference in means this large something that could arise by chance even if the pages were actually all the same?"**</u>

The session times of the 20 people above vary from 155 sec to 195 sec. This scatter (variance) comes from one of two sources. F-statistic-based ANOVA splits the sources of variance into two.

1. **Due to the version:** cases where <u>**differences between versions**</u> produced the variance.

   → This is exactly the <u>**"signal"**</u> we're looking for.

2. **Due to the individual:** cases where the variance arose from <u>**individual tendencies (people in a hurry, people taking their time)**</u>, regardless of the version.

   → This is <u>**"noise"**</u> unrelated to differences between versions.

For example, the observation of the first visitor to Version 1 (164 sec) can be broken down by source like this.

| Piece | Value | Meaning |
| --- | --- | --- |
| Grand mean | 173.9 | People usually stay about this long |
| Version effect | Version 1 mean - grand mean = −1.1 | Version 1 makes people stay slightly less than average (172.8 − 173.9) |
| Individual difference | Observation - Version 1 mean = −8.8 | This person left sooner than the Version 1 average (164 − 172.8) |
| **Total** | **164** |  |

Breaking down all 20 observations this way is called <u>**variance decomposition**</u>. Now we can redefine the question.

"<u>**Is the effect of the version sufficiently larger than individual differences?"**</u>

If it's larger, the version really has an effect; if they're similar, it's just noise.

1. **Summarizing the size of the pieces in a single number: SS (Sum of Squares)**

   Variance decomposition let us split all 20 observations into two pieces each. Now we need to summarize each kind of piece in a single number, and the tool we use is the <u>**sum of squares (SS)**</u>. That's because if we simply added them up, the negatives and positives would cancel out.

   - **Sum of squares of the version effect = 831.4** (the total amount of fluctuation caused by the version)
   - **Sum of squares of the individual differences = 1618.4** (the total amount of fluctuation caused by individual tendencies)
   - Adding the two gives **2449.8** = the total amount of fluctuation

   This can be interpreted as follows: of the reasons session time differs from person to person, **about 34% is due to the page**, and **about 66% is simply due to individual tendencies.**

2. **Making it fair: MS (Mean Square)**

   Here, we shouldn't compare $831.4$ and $1618.4$ directly. The sum of squares always grows as the number of data points (the sample size) grows. Naturally — it's a "sum." In other words, the individual-difference side adds up **20 people's worth**, while the version-effect side comes from **differences among 4 pages**, so comparing the two by their sums of squares is unfair. Therefore, we need to divide each sum of squares by its degrees of freedom to compare them fairly.

   - There are 4 versions, but once the grand mean is fixed, knowing just 3 determines the last one

     → <u>**degrees of freedom = 3**</u>

   - There are 20 individuals, but the last person in each version is determined automatically (since they must sum to 0)

     → <u>**degrees of freedom = 20 − 4 = 16**</u>

   $$
   \text{Version MS} = \frac{831.4}{3} = 277.1 \qquad \text{Individual MS} = \frac{1618.4}{16} = 101.2
   $$

   The result has flipped. In sums of squares — that is, in total amount — individual differences were larger, but **per unit, the version differences are larger.**

3. **Comparing as a ratio: the F-statistic**

   Expressing the version MS and individual MS as a ratio lets us capture, in a single number — the <u>**F-statistic**</u> — how much more effect the version differences had than individual differences.

   $$
   F = \frac{\text{Version MS}}{\text{Individual MS}} = \frac{277.1}{101.2} = 2.74
   $$

   By computing the F-statistic like this, we can tell <u>**how many times larger the version effect was than individual differences**</u>. However, we still don't know the standard for whether this is <u>**"sufficiently" large**</u>, so we can't judge from this one number alone. In other words, we need a <u>**standard**</u>.

4. **Final verdict: the p-value**

   <u>**"In a world where all the pages are the same, if we repeated the same experiment (4 pages × 5 people) countless times, what is the probability (p-value) of getting an F of 2.74 or more?"**</u>

   We can't actually repeat the experiment, but we can compute it using the mathematically defined F-distribution (whose shape is determined by degrees of freedom 3 and 16).

   ![Graph of the F-distribution with degrees of freedom (3, 16), marking the observed F of 2.74, the critical F of 3.24, the p-value area, and the significance-level area](./image/anova-f-distribution.png)

   <details>
   <summary>Code</summary>

   ```py
   import pandas as pd
   import numpy as np
   import matplotlib.pyplot as plt
   import statsmodels.api as sm
   import statsmodels.formula.api as smf
   from scipy import stats

   # 1. Prepare the data (Table 3-3 in the book)
   data = {
       'Page 1': [164, 172, 177, 156, 195],
       'Page 2': [178, 191, 182, 185, 177],
       'Page 3': [175, 193, 171, 163, 176],
       'Page 4': [155, 166, 164, 170, 168],
   }
   four_sessions = pd.DataFrame(
       [(page, time) for page, times in data.items() for time in times],
       columns=['Page', 'Time'],
   )

   # 2. ANOVA table (code from p. 145 of the book)
   model = smf.ols('Time ~ Page', data=four_sessions).fit()
   aov_table = sm.stats.anova_lm(model)
   print(aov_table)

   # 3. Extract the values used in the graph
   f_obs = aov_table.loc['Page', 'F']           # observed F = 2.74
   p_value = aov_table.loc['Page', 'PR(>F)']    # p-value = 0.0776
   df1 = int(aov_table.loc['Page', 'df'])       # treatment degrees of freedom = 3
   df2 = int(aov_table.loc['Residual', 'df'])   # residual degrees of freedom = 16

   alpha = 0.05
   f_crit = stats.f.ppf(1 - alpha, df1, df2)    # F value whose right-tail area is 0.05 (critical value)

   print(f'\nobserved F = {f_obs:.2f}, p-value = {p_value:.4f}')
   print(f'critical F (alpha={alpha}) = {f_crit:.2f}')

   # 4. F-distribution graph
   x = np.linspace(0, 6, 500)
   y = stats.f.pdf(x, df1, df2)

   fig, ax = plt.subplots(figsize=(9, 5))
   ax.plot(x, y, color='black', lw=2, label=f'F distribution (df={df1}, {df2})')

   # p-value area: everything to the right of the observed F (area = 0.0776)
   ax.fill_between(x, y, where=(x >= f_obs), color='tab:blue', alpha=0.35,
                   label=f'p-value area = {p_value:.4f} (F >= {f_obs:.2f})')

   # significance-level area: right of the critical F (area = 0.05), drawn over the p-value area
   ax.fill_between(x, y, where=(x >= f_crit), color='tab:red', alpha=0.45,
                   label=f'alpha area = {alpha} (F >= {f_crit:.2f})')

   # reference lines
   ax.axvline(f_obs, color='tab:blue', ls='--', lw=1.5)
   ax.axvline(f_crit, color='tab:red', ls='--', lw=1.5)
   ax.text(f_obs, ax.get_ylim()[1] * 0.9, f' observed F = {f_obs:.2f}',
           color='tab:blue', ha='right')
   ax.text(f_crit, ax.get_ylim()[1] * 0.8, f' critical F = {f_crit:.2f}',
           color='tab:red', ha='left')

   ax.set_xlabel('F value')
   ax.set_ylabel('Density')
   ax.set_title('One-way ANOVA: observed F vs critical F')
   ax.legend(loc='upper right', bbox_to_anchor=(1, 0.75))
   ax.set_xlim(0, 6)
   ax.set_ylim(bottom=0)

   plt.tight_layout()
   plt.savefig('anova_f_distribution.png', dpi=150)
   plt.show()
   ```

   </details>

   Computing it in code gives <u>**p = 0.0776**</u>, which means <u>**"an F-statistic of 2.74 or more can appear by chance with a probability of about 7.8%."**</u> Since this is greater than the significance level we set, $\alpha=0.05$, we can say that <u>**it's hard to conclude there is a difference among the four versions**</u>.

However,

- **This does not prove that "the pages are all the same."** It means "there isn't yet enough evidence to be confident there is a difference." Five people per page is a very small sample, so gathering more people could change the conclusion.
- **ANOVA only tells you "something differs / nothing differs."** Even if the result were significant, <u>**you'd need to check separately which page is different**</u>.

### 1.4. Two-Way ANOVA

The A/B/C/D test we've discussed so far was a <u>**one-way ANOVA**</u>, with a single varying factor — in the example above, the "version." But now suppose we have data that considers a second factor: <u>**"weekend vs weekday."**</u>

- Version 1 weekend / Version 1 weekday
- Version 2 weekend / Version 2 weekday
- Version 3 weekend / Version 3 weekday
- Version 4 weekend / Version 4 weekday

This is exactly when we need a <u>**two-way ANOVA**</u>. It proceeds much like a one-way ANOVA, but there are more things to test. That is, the question a two-way ANOVA asks becomes <u>**"Does session time differ by version and by weekend/weekday?"**</u>, which involves

- the effect of the version alone (main effect 1)
- the effect of weekend/weekday alone (main effect 2)
- the effect when a particular version and weekend/weekday status combine (<u>**interaction effect**</u>)

It works by testing these three, and the variance decomposition likewise splits the variation into **"between-version variation**," "**between-weekend/weekday variation**," "**interaction variation**," and "**within-group variation (error)**."

## 📚 References

- [practical-statistics-for-data-scientists/python/notebooks/Chapter 3 - Statistical Experiments and Significance Testing.ipynb at master · gedeck/practical-statistics-for-data-scientists](https://github.com/gedeck/practical-statistics-for-data-scientists/blob/master/python/notebooks/Chapter%203%20-%20Statistical%20Experiments%20and%20Significance%20Testing.ipynb)
