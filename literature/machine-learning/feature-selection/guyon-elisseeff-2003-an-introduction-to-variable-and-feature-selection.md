# An Introduction to Variable and Feature Selection

| | |
|---|---|
| **Authors** | Isabelle Guyon (Clopinet), André Elisseeff (Max Planck Institute for Biological Cybernetics) |
| **Year** | 2003 |
| **Type** | Paper — *Journal of Machine Learning Research* 3, 1157–1182 (2003); introduction to the JMLR special issue on variable and feature selection |
| **PDF** | Not hosted in this repository (free to read at JMLR, no open licence) |
| **Link** | [JMLR](https://jmlr.org/papers/v3/guyon03a.html) |
| **Find it** | Use the link above, or [search Google Scholar](https://scholar.google.com/scholar?q=%22An+Introduction+to+Variable+and+Feature+Selection%22+Guyon) |
| **BibTeX** | `guyon2003introduction` |
| **Status** | Reference — read in full; §3 (the small examples), §4 (filters, wrappers, embedded methods) and §6 (validation and the probe method) carry the ideas |

## What it is

The standard survey of how to choose which inputs a predictive model should use. It
sorts the methods into three families and, more usefully, shows with small constructed
examples why the obvious shortcuts fail.

- **Three goals.** Better predictions, faster and cheaper predictors, and a better
  understanding of the data. The paper focuses on the first: picking a subset that builds
  a good predictor, which is not the same as finding every relevant variable.
- **Variable ranking (filters).** Score each variable on its own, by correlation with the
  target, by a one-variable classifier, or by mutual information, and keep the top of the
  list. Cheap and resistant to overfitting, but blind to how variables work together.
- **Four examples that break single-variable ranking (§3).**
  - Two independent, identically distributed noisy copies of the same signal are *not*
    redundant: averaging them cuts the noise by √2.
  - Perfectly correlated variables *are* redundant, but highly correlated ones can still
    be strongly complementary, depending on the direction of the correlation relative to
    the target.
  - A variable that is useless on its own can improve a model when combined with another.
  - Two variables that are each useless can be decisive together (the XOR pattern).
- **Subset selection (§4).**
  - *Wrappers* treat the model as a black box and score candidate subsets by its
    validation performance.
  - *Embedded* methods select during training: tree splits, ℓ₁ or ℓ₀-style penalties,
    and recursive elimination of the smallest weights (RFE).
  - Greedy *forward selection* and *backward elimination* both produce nested subsets.
    Backward elimination judges each variable in the context of the others, so it can
    keep a pair that works only together.
- **Feature construction (§5).** Replace groups of similar variables by a cluster centroid,
  or by a matrix factorisation, or learn features with supervision (information
  bottleneck, mutual-information maximisation).
- **Validation (§6).** Keep a test set apart from all selection decisions. The *probe
  method*: add fake variables (random draws, or shuffled copies of real ones) and discard
  any real variable that scores no better than the fakes. The share of fakes admitted at
  each step bounds the share of falsely selected real variables.
- **Open problems (§7).** Subset selection is unstable when variables are redundant (small
  data changes swap equivalent variables), so bootstrapping and taking the union is
  suggested. Also covered: ranking variables in the context of others (Relief),
  unsupervised selection, and forward versus backward search.
- **Practical advice.** A ten-step checklist, and a recommended baseline: a simple
  predictor with (1) correlation or mutual-information ranking and (2) a nested-subset
  method, before anything elaborate.

## Why it's in the library

**It is the reference for pruning a large, redundant feature set.** Models that forecast
returns from hundreds of overlapping technical features face exactly the problems the
paper lays out: many near-duplicate variables, weak individual signals, and variables
that only matter in combination. Its two most practical ideas are the probe method
(random or shuffled features as a null, so a feature is kept only if it beats noise) and
choosing the subset size by validating nested subsets on held-out data. The §3 examples
are a compact warning against dropping a feature because it looks weak on its own or
correlated with another.

## Links

- [[klusowski-2019-analyzing-cart]] — what a tree's built-in (MDI) importance measures,
  the embedded selection that §4 mentions for CART
- [[freytsis-perelstein-san-2024-anomaly-detection-in-the-presence-of-irrelevant-features]]
  — pure-noise features added to a detector: trees cope, networks degrade; the cost that
  selection is meant to avoid
- [[grinsztajn-oyallon-varoquaux-2022-why-do-tree-based-models-still-outperform-deep-learning-on-tabular-data]]
  — tree models are robust to uninformative features where networks are not
- [[kohavi-john-1997-wrappers-for-feature-subset-selection]] — the paper that defined
  wrappers and strong versus weak relevance, which §4 of the survey builds on
- [[strobl-boulesteix-zeileis-hothorn-2007-bias-in-random-forest-variable-importance-measures]]
  — why tree importance scores favour variables with many split points, and an unbiased fix
