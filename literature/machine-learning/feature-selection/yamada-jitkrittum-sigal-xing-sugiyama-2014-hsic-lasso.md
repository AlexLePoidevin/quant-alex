# High-Dimensional Feature Selection by Feature-Wise Kernelized Lasso

| | |
|---|---|
| **Authors** | Makoto Yamada, Wittawat Jitkrittum, Leonid Sigal, Eric P. Xing, Masashi Sugiyama |
| **Year** | 2014 (arXiv 2012, v4 2019) |
| **Type** | Paper — *Neural Computation* 26(1), 185–207 (2014) |
| **PDF** | Not hosted in this repository (arXiv's default licence does not allow redistribution) |
| **Link** | [arXiv:1202.0515](https://arxiv.org/abs/1202.0515) |
| **Find it** | Use the link above, or [search Google Scholar](https://scholar.google.com/scholar?q=%22High-Dimensional+Feature+Selection+by+Feature-Wise+Kernelized+Lasso%22) |
| **BibTeX** | `yamada2014hsiclasso` |
| **Status** | Reference — read §2 (the method and its mRMR reading); §3 compares it with other methods; §4 is the experiments |

## What it is

**HSIC Lasso**: a convex version of minimum-redundancy-maximum-relevance selection that
captures nonlinear dependence.

- **The method (§2.1).** Build a Gram matrix (Gaussian kernel) for each feature and one
  for the output, and centre them. Then regress the output's matrix on a non-negative
  combination of the features' matrices, with an ℓ1 penalty. Features with non-zero weight
  are selected.
- **Why it is mRMR (§2.2).** Expanding the squared error gives
  − Σ_k α_k HSIC(feature k, y) + ½ Σ_{k,l} α_k α_l HSIC(feature k, feature l):
  - the first term is relevance: kernel dependence on the target;
  - the second is redundancy: kernel dependence between features.

  HSIC (Hilbert-Schmidt independence criterion) is zero only under independence when the
  kernel is universal. It replaces mutual information, which is hard to estimate.
- **Global optimum (§2.4).** The problem is an ordinary non-negative Lasso with n² "rows"
  and d columns, so it has a single global solution and needs no greedy search, unlike mRMR
  or forward HSIC selection.
- **Cost.** The naive version needs n²·d memory. A table lookup for the kernel brings
  memory down to O(dn); for larger n the authors suggest stability selection on
  subsamples.
- **Variants.** NOCCO Lasso (normalised cross-covariance, less sensitive to kernel width)
  and group-lasso or elastic-net penalties.
- **Experiments (§4):**
  - on synthetic additive and non-additive data, it recovers the true features where
    additive models (SpAM) fail on the non-additive case;
  - on image and microarray sets with 2,400–31,000 features and only 100–210 samples, it is
    competitive with or better than mRMR, QPFS, cKTA, forward HSIC selection and FVM.

## Why it's in the library

It is the standard nonlinear, model-free filter that keeps the relevance-minus-redundancy
idea of mRMR but solves it as one convex problem. That makes it a natural reference point
for kernel-dependence feature screening.

Its design case is **many features and few samples**. The cost grows with n², so on panels
with millions of rows it can only be run on subsamples (stability selection). With a weak
target, the relevance terms are tiny next to the feature-to-feature redundancy terms, the
same scale imbalance that Brown et al. warn about for mutual-information filters.

## Links

- [[peng-long-ding-2005-feature-selection-based-on-mutual-information]] — mRMR, which HSIC
  Lasso turns into a convex problem with a kernel dependence measure
- [[brown-pocock-zhao-lujan-2012-conditional-likelihood-maximisation]] — why relevance
  must not be swamped by redundancy terms; HSIC Lasso, like mRMR, has no class-conditional
  term
- [[guyon-elisseeff-2003-an-introduction-to-variable-and-feature-selection]] — embedded
  methods; Lasso-type selection is the classic example
