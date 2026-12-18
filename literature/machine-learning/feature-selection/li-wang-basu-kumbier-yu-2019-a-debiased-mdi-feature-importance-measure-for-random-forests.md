# A Debiased MDI Feature Importance Measure for Random Forests

| | |
|---|---|
| **Authors** | Xiao Li, Yu Wang, Karl Kumbier, Bin Yu (UC Berkeley), Sumanta Basu (Cornell) |
| **Year** | 2019 |
| **Type** | Paper — *Advances in Neural Information Processing Systems* 32 (NeurIPS 2019); 11pp, proofs in the supplement. Code: github.com/shifwang/paper-debiased-feature-importance |
| **PDF** | Not hosted in this repository (proceedings and arXiv copies carry no open licence) |
| **Link** | [NeurIPS proceedings](https://papers.nips.cc/paper_files/paper/2019/hash/702cafa3bb4c9c86e4a3b6834b45aedd-Abstract.html) · [arXiv:1906.10845](https://arxiv.org/abs/1906.10845) |
| **Find it** | Use the links above, or [search Google Scholar](https://scholar.google.com/scholar?q=%22A+Debiased+MDI+Feature+Importance+Measure+for+Random+Forests%22) |
| **BibTeX** | `li2019debiased` |
| **Status** | Reference — read in full; §2.2 (the bias bound) and §3 (MDI as a covariance, and MDI-oob) carry the ideas |

## What it is

The paper explains *why* impurity importance (MDI, the "gain" importance of tree libraries)
credits pure-noise features, and fixes it cheaply with out-of-bag data.

- **How large the bias is (§2.2, Theorem 1).** Take noise features independent of the
  target and of the relevant features. Across trees with minimum leaf size m and depth d
  on n samples and p features, the expected total MDI of all noise features is at most
  about d·log(np)/m. There is a matching lower bound of order log p / m.
  - **Deep trees with small leaves are the worst case.** The bias is roughly inversely
    proportional to leaf size and only logarithmic in the number of features.
  - **Categorical noise is less of a problem.** With a bounded number of categories the
    bound improves to d·log p / m, because there are fewer cutpoints to search. This is
    the theory behind Strobl et al.'s 2007 finding.
  - **Practical cure:** compute MDI from shallow trees, or only from the top levels of a
    deep tree (leaf size above about √n).
- **MDI is an in-sample covariance (§3.1, Proposition 1).** A feature's MDI in a tree equals
  the sample covariance between y and that feature's contribution to the tree's
  prediction. The contribution is the sum of changes in the node mean at that feature's
  splits, the Saabas "treeinterpreter" decomposition. The bias comes from measuring that
  covariance on the *same* data that grew the tree.
- **MDI-oob (§3.2).** Compute the same covariance on each tree's out-of-bag samples instead.
  It costs about as much as predicting on the OOB rows. A naive alternative, recomputing
  each node's impurity decrease on OOB data, does not work: an impurity decrease is never
  negative, so the bias stays.
- **Experiments (§4):**
  - **The Strobl-style simulation** (one continuous feature, categorical features with 2–20
    values, only the binary one informative): MDI on noise features falls sharply as leaf
    size grows from 1 to 50 and rises with depth. MDI-oob removes most of this.
  - **Noise detection** (50 discrete features, 5 relevant, scored by AUC; plus the same
    test on a ChIP genomics dataset with noise features permuted): MDI-oob is best or tied
    best against MDA, cforest, SHAP, ranger's corrected Gini, UFI and plain MDI, for both
    deep and shallow trees.
  - **Larger leaves help every method.**
  - **Weak signals hurt permutation importance (MDA)** in some cases. When accuracy is low,
    shuffling a relevant feature barely changes it.
- **Limits:** the theory assumes noise features are independent of the relevant ones.
  Correlated features are left as an open question, and so is ranking the relevant
  features against each other rather than separating them from noise.

## Why it's in the library

It gives the mechanism and the scaling for a bias that practitioners meet in every
gradient-boosting importance plot. Split-gain importance is fitted on the training data,
so it grows with tree depth and with how finely a feature can be split, whether or not
the feature predicts anything. The general lesson matches honest estimation: **score
importance on data the trees didn't train on.** Out-of-bag MDI is one way; held-out
permutation importance is another. It also notes that **SHAP computed on training data
shares the same depth-dependent bias**, so SHAP rankings belong in diagnostics, not in
keep/drop decisions.

## Links

- [[strobl-boulesteix-zeileis-hothorn-2007-bias-in-random-forest-variable-importance-measures]]
  — the empirical finding this paper explains: impurity importance prefers features with
  many split points
- [[strobl-boulesteix-kneib-augustin-zeileis-2008-conditional-variable-importance-for-random-forests]]
  — the correlated-feature problem that this paper leaves open
- [[klusowski-2019-analyzing-cart]] — what MDI measures for a single CART tree
- [[guyon-elisseeff-2003-an-introduction-to-variable-and-feature-selection]] — embedded
  selection with trees, and why importance must be validated on held-out data
