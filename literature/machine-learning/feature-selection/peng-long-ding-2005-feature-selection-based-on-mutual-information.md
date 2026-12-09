# Feature Selection Based on Mutual Information: Criteria of Max-Dependency, Max-Relevance, and Min-Redundancy

| | |
|---|---|
| **Authors** | Hanchuan Peng, Fuhui Long, Chris Ding (Lawrence Berkeley National Laboratory) |
| **Year** | 2005 |
| **Type** | Paper — *IEEE Transactions on Pattern Analysis and Machine Intelligence* 27(8), 1226–1238 (2005) |
| **PDF** | Not hosted in this repository (IEEE copyright, no open licence) |
| **Link** | [DOI 10.1109/TPAMI.2005.159](https://doi.org/10.1109/TPAMI.2005.159) |
| **Find it** | Use the DOI above, or [search Google Scholar](https://scholar.google.com/scholar?q=%22Feature+Selection+Based+on+Mutual+Information%22+Peng+Long+Ding) |
| **BibTeX** | `peng2005feature` |
| **Status** | Reference — read in full; §2 (the criteria and the equivalence proof) and §3 (the two-stage algorithm) carry the ideas |

## What it is

The paper behind mRMR (minimum redundancy, maximum relevance), the most widely used
mutual-information filter for choosing features.

- **Three criteria.**
  - *Max-Dependency*: choose the set whose features jointly carry the most mutual
    information about the target. This is the ideal, but it needs high-dimensional joint
    densities, which are slow to estimate and unreliable when samples are few.
  - *Max-Relevance*: keep the features with the highest individual mutual information
    with the target. Cheap, but the top features are often near-copies of each other.
  - *Min-Redundancy*: prefer features with little mutual information with each other.
- **mRMR.** Add features one at a time; at each step pick the candidate that maximises
  its relevance to the target minus its average mutual information with the features
  already chosen. Only one- and two-variable densities are needed.
- **The main result (§2.3).** For one-at-a-time (greedy forward) selection, mRMR is
  equivalent to Max-Dependency: the joint-information gain from adding a feature splits
  into a relevance term and a redundancy term. So mRMR is a cheap, exact first-order
  approximation of the ideal criterion, not just a heuristic.
- **Two-stage algorithm (§3).**
  1. Run mRMR to get nested candidate sets, compute cross-validated error along them,
     and pick the size where error is low and stable.
  2. Run a wrapper (forward or backward elimination with the actual classifier) inside
     that small candidate set to find a compact final subset.
- **Experiments.** Four data sets (handwritten digits, arrhythmia, and two gene-expression
  sets with thousands of features and fewer than 100 samples), three classifiers (naive
  Bayes, SVM, LDA). Mutual information comes from discretisation or Parzen windows.
  - mRMR matches Max-Dependency on large samples and beats it when samples are scarce,
    because the joint densities become unreliable; it is also far faster.
  - mRMR beats Max-Relevance in almost every case, and wrappers find better compact
    subsets inside mRMR candidates than inside Max-Relevance candidates.
- **Caveats the authors note.** Error curves fluctuate as features are added; the
  difference form (relevance − redundancy) can still admit a redundant but highly
  relevant feature; a quotient form penalises redundancy more but is less robust once a
  wrapper removes features.

## Why it's in the library

**It is the standard method for cutting a large set of overlapping features down to
complementary ones.** Return-forecasting feature sets contain many near-duplicates
(several lookbacks of the same idea), and picking by individual strength fills the
model with copies. mRMR gives a principled greedy order: relevance to the target,
penalised by overlap with what is already chosen, measured with mutual information so
nonlinear dependence counts. Its two-stage recipe (a cheap filter to get nested
candidates, then validation on the real model to choose the size and final subset)
is a practical template for selection on a fixed budget.

## Links

- [[guyon-elisseeff-2003-an-introduction-to-variable-and-feature-selection]] — the
  survey that frames filters, wrappers and nested subsets; mRMR is a filter built to
  fix the redundancy problem it describes
- [[klusowski-2019-analyzing-cart]] — what a tree's built-in importance measures, the
  embedded alternative to a mutual-information filter
- [[brown-pocock-zhao-lujan-2012-conditional-likelihood-maximisation]] — shows mRMR is
  one low-order approximation of a conditional-likelihood objective, and compares it with
  JMI and CMIM
- [[yamada-jitkrittum-sigal-xing-sugiyama-2014-hsic-lasso]] — HSIC Lasso, the same
  relevance-minus-redundancy idea solved as one convex problem with a kernel dependence
  measure
