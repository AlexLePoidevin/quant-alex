# Wrappers for Feature Subset Selection

| | |
|---|---|
| **Authors** | Ron Kohavi (Silicon Graphics), George H. John (Epiphany Marketing Software) |
| **Year** | 1997 |
| **Type** | Paper — *Artificial Intelligence* 97(1–2), 273–324 (1997) |
| **PDF** | Not hosted in this repository (Elsevier copyright, no open licence) |
| **Link** | [DOI 10.1016/S0004-3702(97)00043-X](https://doi.org/10.1016/S0004-3702(97)00043-X) |
| **Find it** | Use the DOI above, or [search Google Scholar](https://scholar.google.com/scholar?q=%22Wrappers+for+Feature+Subset+Selection%22+Kohavi+John) |
| **BibTeX** | `kohavi1997wrappers` |
| **Status** | Reference — read in full; §2 (relevance versus optimality, filters versus wrappers) and §6 (overfitting the selection) carry the ideas |

## What it is

The paper that named and defined the wrapper approach: choose features by running the
actual learning algorithm on candidate subsets and keeping the subset with the best
estimated accuracy.

- **Strong and weak relevance (§2.2).** Earlier definitions of a "relevant" feature all
  give wrong answers on a small example (XOR with negated copies of features). The fix is
  two degrees, defined against the ideal (Bayes) classifier:
  - *strongly relevant*: removing it alone loses accuracy, so it is indispensable;
  - *weakly relevant*: not strongly relevant, but it helps some subset of the other
    features (for example, one of two exact copies);
  - *irrelevant*: neither.
- **Relevance is not optimality (§2.3).** A real algorithm, with finite data and a
  restricted model, may do better *without* a strongly relevant feature, and can need an
  "irrelevant" one (a constant input that acts as a threshold). So the best subset depends
  on the algorithm and the data, not on relevance alone.
- **Where filters fail.** Filters score features without the model. Examples:
  - *Corral*: a feature that matches the label 75% of the time is picked by every filter
    and by the tree's own root split, and it makes the tree worse;
  - a symmetric target where every filter must rank all features equally, yet naive
    Bayes improves when any one is removed.
- **The wrapper (§2.5).** Search over subsets (add or remove one feature at a time),
  scoring each by repeated five-fold cross-validation, with a tiny penalty per feature to
  break ties toward smaller sets.
  - Hill-climbing stops at local optima; best-first search with a stale-search stop does
    better.
  - *Compound operators* (§4) combine the best single moves, making backward elimination
    from the full set affordable.
- **Results.** On real data sets the wrapper improves ID3, C4.5 and naive Bayes on some
  data sets and seldom hurts, while using far fewer features; it beats the Relief filter.
- **Overfitting the selection (§6).** Searching many subsets with the same validation
  estimate finds subsets that look good by chance: on pure-noise data with 100 rows the
  chosen subset's estimate was 26% optimistic. The selected subset must be scored on data
  that played no part in the search (an outer loop or a separate test set).
- **Search under noisy scores (§7).** Because each subset's score is itself an estimate,
  selection is a trade-off between exploring more subsets and estimating each more
  precisely; racing candidates until one is clearly ahead is one answer.

## Why it's in the library

**It is the reference for model-in-the-loop selection and for its main danger.** With weak
signals, as in return forecasting, the decisive question is not whether a feature is
"relevant" but whether *this* model, on *this* amount of data, predicts better with it.
The paper makes that the definition. It is equally clear about the cost: the more subsets
are compared on one validation set, the more the winner's score overstates its future
performance. That argues for few, pre-registered comparisons, nested subsets rather than
open search, and a final test on data never used for selection.

## Links

- [[guyon-elisseeff-2003-an-introduction-to-variable-and-feature-selection]] — the later
  survey that sets wrappers beside filters and embedded methods
- [[peng-long-ding-2005-feature-selection-based-on-mutual-information]] — a filter (mRMR)
  used to shortlist candidates before a wrapper, the two-stage design this paper motivates
- [[brown-pocock-zhao-lujan-2012-conditional-likelihood-maximisation]] — places strong
  relevance in the likelihood framework (the Markov blanket)
- [[klusowski-2019-analyzing-cart]] — what a tree's split-based importance measures
- [[strobl-boulesteix-kneib-augustin-zeileis-2008-conditional-variable-importance-for-random-forests]]
  — conditional permutation importance: whether a feature adds anything given its
  correlated neighbours
