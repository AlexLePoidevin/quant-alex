# Conditional Likelihood Maximisation: A Unifying Framework for Information Theoretic Feature Selection

| | |
|---|---|
| **Authors** | Gavin Brown, Adam Pocock, Ming-Jie Zhao, Mikel Luján (University of Manchester) |
| **Year** | 2012 |
| **Type** | Paper — *Journal of Machine Learning Research* 13, 27–66 (2012) |
| **PDF** | Not hosted in this repository (free to read at JMLR, no open licence) |
| **Link** | [JMLR](https://jmlr.org/papers/v13/brown12a.html) |
| **Find it** | Use the link above, or [search Google Scholar](https://scholar.google.com/scholar?q=%22Conditional+Likelihood+Maximisation%22+Brown+Pocock+Zhao+Lujan) |
| **BibTeX** | `brown2012conditional` |
| **Status** | Reference — read §3 (the derivation), §4.3 and §9 (findings and advice); §5–6 are the experiments |

## What it is

A derivation showing that the many mutual-information filters (MIM, MIFS, mRMR, JMI,
CMIM, DISR and others) are all approximations of one objective, and an experiment that
compares them.

- **Start from an objective, not a heuristic (§3).** Take the conditional likelihood of
  the labels given the selected features. Its loss splits into three terms:
  1. how well the model uses the selected features;
  2. **I(unselected ; Y | selected)**, the information about the label left in the
     features not chosen; this is the only term feature selection controls;
  3. the irreducible noise H(Y | all features).
- **Greedy selection is greedy likelihood maximisation.** Adding the feature with the
  largest conditional mutual information I(X_k ; Y | S) gives the largest possible gain in
  likelihood; removing the one with the smallest loses the least. The Markov blanket
  algorithm IAMB is this procedure, and the minimal optimal set is the Markov boundary,
  which coincides with Kohavi & John's strongly relevant features.
- **Every filter is a low-order approximation (§4).** I(X_k ; Y | S) needs densities over
  all of S, which cannot be estimated once S is large. Expanding it gives relevance
  I(X_k ; Y), minus redundancy with the chosen features, plus a *class-conditional* term
  I(X_k ; X_j | Y) (redundancy that the label explains). Each published criterion keeps
  some of these pairwise terms with particular weights, which amounts to an assumption
  about the data.
- **What matters in practice (§5–6, §9.2).** On 22 data sets with a nearest-neighbour
  classifier:
  - the balance between relevance and redundancy matters most: criteria where the sum of
    redundancy terms grows with the number of chosen features and swamps relevance (MIFS,
    CIFE) are least accurate and least stable;
  - leaving out the class-conditional term (as mRMR does) is usually fine, but blinds the
    criterion to features that only matter together (the MADELON benchmark);
  - recommended: **JMI**, score(X_k) = Σ_{j∈S} I(X_k X_j ; Y), the best trade-off of
    accuracy and stability; CMIM when speed matters; plain mutual information (MIM) when
    data are very scarce, as it is the most stable.

## Why it's in the library

**It explains what a mutual-information filter is actually optimising, and so what it
assumes.** Each criterion becomes a statement about which dependencies can be ignored,
rather than a hand-made relevance-minus-redundancy score. Two lessons carry over to weak,
noisy targets such as returns. Redundancy terms must not swamp relevance, which is a real
risk when signals are tiny and features overlap heavily. And the ideal criterion,
information added *given what is already selected*, is exactly what a model retrained
with and without a feature measures directly.

## Links

- [[peng-long-ding-2005-feature-selection-based-on-mutual-information]] — mRMR, one of the
  criteria unified here (balanced, but without the class-conditional term)
- [[kohavi-john-1997-wrappers-for-feature-subset-selection]] — strong and weak relevance,
  which this framework links to the Markov blanket
- [[guyon-elisseeff-2003-an-introduction-to-variable-and-feature-selection]] — the survey
  whose features-useful-only-together examples motivate the class-conditional term
- [[yamada-jitkrittum-sigal-xing-sugiyama-2014-hsic-lasso]] — a kernel, convex relative of
  mRMR with the same pairwise relevance and redundancy terms
- [[strobl-boulesteix-kneib-augustin-zeileis-2008-conditional-variable-importance-for-random-forests]]
  — the marginal-versus-conditional distinction for random-forest permutation importance
