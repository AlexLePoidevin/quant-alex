# Machine learning

Model families and the theory of why they work: what a neural network actually learns,
when trees beat deep nets, and how representations are learned and
compressed.

| Folder | What's in it |
|---|---|
| `deep-learning-theory` | *A network learns features* → *a wide network is a fixed kernel*: the neural tangent kernel, lazy vs rich (µP) training, finite-width fluctuations; why networks that can memorise random labels still generalise; scaling as learning from the NTK spectral tail; Hessian, gradient and weight spectra explained by neural collapse; depth separation, where one extra layer can beat exponential width; the jamming transition and the lazy-versus-feature-learning phase diagram; how ReLU layers simplify the topology (Betti numbers) of tangled classes, and why tanh does it more slowly; a survey of kernel, sparse-coding, matrix-factorisation and manifold explanations of what networks learn |
| `tree-ensembles-and-tabular-data` | *Learn a representation first* → *split on the raw features*: gradient-boosted trees against deep nets on tabular data and on windowed time series, a proof of what a single tree cannot generalise to and why sums of trees do better, why CART has small bias and what MDI feature importance measures, a controlled test of trees and networks when most features are pure noise, forests that split on contiguous patches of structured inputs, and forests for curved (hyperbolic, spherical, product-manifold) embeddings |
| `feature-selection` | Choosing which inputs a model should use: the standard survey of variable and feature selection (filters, wrappers, embedded methods, nested subsets, random probes as a null), the paper that defined wrappers and strong versus weak relevance, and warned that searching many subsets overfits the validation score, mutual-information selection that trades relevance to the target against redundancy with features already chosen (mRMR), and the derivation showing that such mutual-information filters all approximate one conditional-likelihood objective (JMI recommended), HSIC Lasso, a convex kernel version of mRMR that captures nonlinear dependence, why random-forest importance scores favour variables with many possible split points (and how to fix it), a conditional permutation importance that stops correlated features from taking credit for their neighbours, and why impurity (gain) importance credits noise in deep trees, fixed by scoring it out of bag |
| `representation-learning` | What a model should keep: the 2013 review of representation learning (autoencoders, Boltzmann machines, manifold learning, disentangling factors), energy-based models and LeCun's joint embedding predictive architecture (JEPA), the Information Bottleneck measured on LLMs as they train, common sense as a representation problem for language models (COMET, ATOMIC), and how trained networks untangle object manifolds layer by layer (classification capacity, manifold radius and dimension) |
| `quantum-cognition-ml` | Data as states in a Hilbert space (Qognitive's QCML programme, its cognitive-science foundation, and the matrix geometry behind it) |

The geometry these models run into (the curse of dimensionality, intrinsic dimension,
manifold learning, PCA and ICA) is in `../high-dimensional-geometry/`. The finance-specific
nonlinear factor models (IPCA, autoencoders) are in
`../factor-models-and-asset-pricing/machine-learning-factor-models/`. They are the
benchmark that any method here has to beat on returns.
