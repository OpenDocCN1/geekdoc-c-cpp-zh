Answer the following:

+   a) Using a Bayesian belief model, what is the state variable?

+   b) What is the transition function for the belief model?

+   c) Write out the expected value of a policy X^π(S^n) using the expectation operator E. Be sure to index the operator to indicate which random variables are involved, as in E_μ or E_W (or E_{W_1,...,M}). You can show conditioning by using E_{W|μ} (this is the expectation over the observed reduction W given we know the true mean μ).

4.14 — We might reasonably think that the parameter θ^IE should depend on the number of experiments remaining in our budget, which means that θ^IE needs to be a function of n (or equivalently, it would be a function of the remaining experiments N - n). There are two ways to represent this function. Discuss (without any programming) the strengths of each approach, and the computational challenges that would be involved.

+   a) Lookup table - Instead of searching over a scalar θ^IE, we would have to search over a vector θ^IE_n.

+   b) Parametric - We might assume a function form such as θ^IE = θ^slope(N - n), where now we just have to tune the scalar θ^slope.

4.15 — We have approached this problem as if we are solving the problem for each patient. Imagine that we have I patients indexed by i = 1, ..., I, remembering that X I might be 10 million patients. Finding a vector of estimates p̄ = (p̄_ix)_{x∈X} for each patient would be written p̄ = (p̄_i)_{i=1}^I where each p̄_i = (p̄_ix)_{x∈X}. Creating 10 million estimates seems a bit clumsy. Imagine instead that each patient has a vector of attributes a = (a_1, ..., a_M) where a ∈ A. There may be a lot of attributes, in which case the set A would be quite large, but we may choose a small subset so that A is not as big, such as gender and whether they smoke. We can again use two different representations of p̄_ax. As before, discuss the strengths and computational challenges of each of the following ways of modeling p̄_ax: