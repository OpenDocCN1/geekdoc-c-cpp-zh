What these models will fail to do is provide a single, unified, consistent set of dynamics for the entire volatility surface. To accomplish this, we will need to rely on a more realistic and advanced model. There are three approaches that we can rely on try to make our SDEs more accurately reflect market dynamics:

+   - Stochastic Volatility: allow volatility, \(\sigma\) to be governed by a stochastic process
+   - Jump Process: allow jumps in the underlying asset price.
+   - Local Volatility: allow volatility, \(\sigma\), to be a deterministic function parameterized by state.

In the following sections, we explore each of these three approaches in more detail.

# 8.2 STOCHASTIC VOLATILITY MODELS

# 8.2.1 Introduction

In the models we have seen so far in this chapter, the volatility, or \(\sigma\) parameter has been a constant. In the real-world, this is not what we observe and thus may be unrealistic assumption. In fact, if we consider equity markets we observe heightened levels of volatility when asset prices decline. This negative correlation between volatility and asset prices is a persistent feature we observe in markets and is something we may want to incorporate into our models.

In particular, the presence of this negative correlation makes it appealing to consider the level of volatility to be a function of the current asset price rather than constant. There are two ways to achieve this. The first approach would be to create a deterministic volatility function. We explore this approach in section 8.4.

Stochastic Volatility models, instead attempt to incorporate skew into the volatility surface via the addition of another stochastic component which is followed by the asset's volatility or variance. Importantly, these two stochastic processes may be correlated. This is an important feature that we will find will be critical for helping us match the observed skew behavior in markets.

Clearly, attaching another stochastic process to our problem adds a great deal of complexity, and as a result in these classes of models we should not expect a closed form solution to be available. Fortunately, however, Fourier techniques, which are discussed in chapter 9, enable us to solve option pricing problems efficiently for many such models. In certain other cases, as we will see with the SABR model, efficient pricing algorithms exist in the form of asymptotic approximations. Additionally, in stochastic volatility models the traditional delta-hedging based replication arguments that motivate risk-neutral pricing need to be extended to account for incorporation, and hedging of a second source of randomness. In this book this theory is taken for granted, however, interested readers should consult [80] for a rigorous treatment of this derivation.

In practice, we will find that in many cases the added complexity of a stochastic volatility model is warranted by the increased ability to match the behavior of