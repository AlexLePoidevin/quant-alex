# Conditional Variable Importance for Random Forests

| | |
|---|---|
| **Authors** | Carolin Strobl, Thomas Kneib, Thomas Augustin (LMU Munich), Anne-Laure Boulesteix (Sylvia Lawry Centre, Munich), Achim Zeileis (WU Vienna) |
| **Year** | 2008 |
| **Type** | Paper — *BMC Bioinformatics* 9, 307 (2008); open access, CC BY 2.0 |
| **PDF** | `strobl-boulesteix-kneib-augustin-zeileis-2008-conditional-variable-importance-for-random-forests.pdf` (in this folder) |
| **Link** | [doi.org/10.1186/1471-2105-9-307](https://doi.org/10.1186/1471-2105-9-307) |
| **BibTeX** | `strobl2008conditional` |
| **Status** | Reference — read in full; §2.4 (which null hypothesis a permutation tests) and §2.5 (the conditional scheme) carry the ideas |

## What it is

The paper shows that random-forest permutation importance overstates *correlated*
features, and gives a conditional permutation that largely fixes this.

- **Simulation (§2.1).** y is linear in 12 Gaussian features with coefficients
  (5, 5, 2, 0, −5, −5, −2, 0, 0, 0, 0, 0). Only X1–X4 are correlated with each other
  (ρ = 0.9). So X1, X2 and X5, X6 matter equally, but only the first pair has correlated
  neighbours. The forests are `cforest` with mtry 1, 3 and 8, run 500 times.
- **Two sources of bias:**
  - **Tree building (§2.2):** the first split looks at each feature only marginally. So
    X3 and X4, which are weak or useless but correlated with X1 and X2, are chosen as
    often as the strong features when mtry = 1. Even at larger mtry they are chosen more
    often than the equally strong but uncorrelated X5 and X6.
  - **The permutation itself (§2.4):** permuting Xj against everything tests the null
    "Xj is independent of both Y *and* the other features Z". A correlated feature
    breaks the second part, so it gets importance just for being correlated, whether or
    not it adds anything about Y.
- **Conditional permutation (§2.5).** It tests the null that Xj is independent of Y
  *given* Z, by permuting Xj only within cells where Z is roughly constant. The cells come
  from the fitted tree itself: every cutpoint the tree uses on a conditioning variable
  splits the whole sample space, and Xj is shuffled within the resulting grid.
  - **Which variables to condition on:** those correlated with Xj above a threshold (they
    use |r| ≥ 0.2). For mixed variable types, conditional-inference p-values serve
    instead.
  - **Why it stays tractable:** the grid is per tree, so its size is limited by tree
    depth, not by how many features there are.
- **Results (§3):**
  - with marginal permutation, the correlated features are strongly overstated, worst at
    small mtry;
  - with conditional permutation, X1, X2 and X5, X6 score about the same, and X3, X4
    drop;
  - some preference for correlated weak features remains, but much less;
  - conditional scores also vary less from run to run.
- **Application (§4).** In peptide-binding data (104 correlated amino-acid properties),
  conditioning re-orders the mid-ranked features. Two that were correlated with an
  influential feature drop below one that was only correlated with noise.
- **Advice:** try several mtry values when features are correlated. Grow enough trees that
  importance doesn't change with the random seed before comparing schemes.

## Why it's in the library

It names the question a permutation importance answers. The marginal version asks "does
this feature carry information about the target *or* about the other features?". The
conditional version asks "does it add information *given* its correlated neighbours?".
With blocks of near-duplicate features, marginal scores spread credit across the block
and lift redundant members. There are two standard responses:

- permute the whole correlated **group together**, which answers what the group is worth;
- permute **conditionally** within it, which answers which member adds something beyond
  the others.

The second is the natural tool for choosing representatives inside a cluster once the
cluster itself has been kept.

## Links

- [[strobl-boulesteix-zeileis-hothorn-2007-bias-in-random-forest-variable-importance-measures]]
  — the companion paper: bias toward features with many split points, and why
  subsampling and conditional inference trees are used here
- [[kohavi-john-1997-wrappers-for-feature-subset-selection]] — strong versus weak
  relevance; conditional importance is close to asking whether a feature is strongly
  relevant given the others
- [[brown-pocock-zhao-lujan-2012-conditional-likelihood-maximisation]] — the same
  marginal-versus-conditional distinction for mutual-information filters
- [[guyon-elisseeff-2003-an-introduction-to-variable-and-feature-selection]] — redundancy
  and correlated variables in feature selection, and random probes as a null
- [[li-wang-basu-kumbier-yu-2019-a-debiased-mdi-feature-importance-measure-for-random-forests]]
  — debiasing impurity importance out of bag; correlated features left open
