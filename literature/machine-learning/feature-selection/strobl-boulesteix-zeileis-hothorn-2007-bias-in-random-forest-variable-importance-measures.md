# Bias in Random Forest Variable Importance Measures: Illustrations, Sources and a Solution

| | |
|---|---|
| **Authors** | Carolin Strobl (LMU Munich), Anne-Laure Boulesteix (TU Munich), Achim Zeileis (WU Vienna), Torsten Hothorn (Erlangen-Nürnberg) |
| **Year** | 2007 |
| **Type** | Paper — *BMC Bioinformatics* 8, 25 (2007); open access, CC BY 2.0 |
| **PDF** | `strobl-boulesteix-zeileis-hothorn-2007-bias-in-random-forest-variable-importance-measures.pdf` (in this folder) |
| **Link** | [doi.org/10.1186/1471-2105-8-25](https://doi.org/10.1186/1471-2105-8-25) |
| **BibTeX** | `strobl2007bias` |
| **Status** | Reference — read the simulation results (null and power cases), "Sources of variable importance bias" and the conclusion; the RNA-editing application illustrates the R usage |

## What it is

The paper shows that random-forest importance scores are biased by the *type* of a
variable, not only by how informative it is. It then traces where the bias comes from
and gives a fix.

- **Setup.** A binary response is predicted from five variables, n = 120:
  - one continuous variable;
  - four categorical variables with 2 to 20 categories.

  Two cases are run 1,000 times each:
  - **null case:** nothing is informative;
  - **power case:** only the 2-category variable X2 is informative.
- **Measures tested.** Selection frequency, Gini importance (the mean decrease in
  impurity, MDI) and permutation importance. Each is tested in two forests:
  - `randomForest` (CART trees);
  - `cforest` (conditional inference trees).

  Each forest uses either the bootstrap or subsampling without replacement at 0.632·n.
- **Gini importance is the worst.** In the null case it rises steadily with the number of
  categories, and the continuous variable scores highest. In the power case the
  uninformative many-category and continuous variables can outrank the truly informative
  two-category one.
- **Permutation importance is unbiased in the mean but not in the spread.** For uninformative
  variables the mean is about zero. But the *variance* grows with the number of
  categories and is largest for the continuous variable. So in any single run a
  many-valued noise variable can look important, or a real one can look unimportant.
  - The scaled version (the `randomForest` default) also depends on the number of trees,
    so its magnitude should not be read on its own.
- **Two sources of bias:**
  - **Split selection inside each tree:** CART picks the variable with the best Gini gain
    over all its cutpoints. A variable with more possible cutpoints gets more chances to
    look good by luck, a multiple-testing effect.
  - **Bootstrap sampling with replacement** creates associations between predictors and
    response even in unbiased trees, and these also favour variables with many
    categories.
- **The fix.** Use conditional inference trees (`cforest`, R package `party`). They choose
  splits by permutation-test p-values, so every variable is judged on the same scale.
  Combine them with **subsampling without replacement**. Only this combination gave
  unbiased selection frequencies and stable permutation importance in both cases, and it
  predicted slightly better too.
- **Practical advice:**
  - repeat permutation importance under several random seeds before reading it, because
    one permutation is noisy;
  - when all variables are continuous with similar resolution, the bias matters much
    less.

## Why it's in the library

It explains why split-gain importance, the "gain" or "split" importance in
gradient-boosting libraries, cannot rank mixed features. A continuous feature with many
cutpoints is preferred over a calendar or regime variable with a handful of values,
whatever their true value. Permutation importance on held-out data avoids the mean bias.
The variance bias still applies, though: the noise in a permutation score depends on the
variable's resolution. So a null built from noise features is only a fair yardstick if
the noise matches the real features' type. Repeated permutations should be averaged.

## Links

- [[klusowski-2019-analyzing-cart]] — what a CART tree's built-in impurity (MDI) importance
  measures, and why split choice favours some variables
- [[guyon-elisseeff-2003-an-introduction-to-variable-and-feature-selection]] — embedded
  selection with trees, and random probes as a null for deciding what to keep
- [[kohavi-john-1997-wrappers-for-feature-subset-selection]] — the alternative of judging
  features by retraining without them rather than by a model's internal scores
- [[freytsis-perelstein-san-2024-anomaly-detection-in-the-presence-of-irrelevant-features]]
  — trees ignoring pure-noise features in practice, with importance used to check it
- [[strobl-boulesteix-kneib-augustin-zeileis-2008-conditional-variable-importance-for-random-forests]]
  — the follow-up: permutation importance also overstates correlated features; a
  conditional permutation fixes most of it
- [[li-wang-basu-kumbier-yu-2019-a-debiased-mdi-feature-importance-measure-for-random-forests]]
  — the theory behind the impurity bias (it grows with depth and the number of cutpoints)
  and an out-of-bag fix
