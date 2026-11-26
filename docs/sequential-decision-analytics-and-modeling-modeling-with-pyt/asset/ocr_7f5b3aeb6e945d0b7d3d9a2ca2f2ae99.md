# 1.5 Modeling uncertainty

For many complex problems (supply chains, energy systems, and public health are just a few), identifying and modeling the different forms of uncertainty can be a rich and complex exercise. We are going to hint at the issues that arise, but we are not going to attempt a thorough discussion of this dimension.

Uncertainty is communicated to our model through two mechanisms: the initial state S0, which is where we would model the parameters of probability distributions describing quantities and parameters that we do not know perfectly, and the exogenous information process W1, ..., WT.

# 1.5.1 The initial state variables S0

The initial state variable may contain deterministic parameters or initial values of dynamically varying quantities and parameters. If this is all that is in the initial state, then it is not capturing any form of uncertainty.

There are many problems where we do not know some quantities or parameters, but can represent what we do know through the parameters of a probability distribution. Some examples are:

+   - The response of a patient to a new medication.
+   - How a market will respond to a change in price.
+   - How many salable heads of lettuce we have in inventory (an uncertain number may have wilted and are no longer salable).
+   - The time at which a box of inventory previously ordered from China will arrive.
+   - The amount of deposits to a mutual fund vary randomly around a mean \(\lambda\), but we do not know what \(\lambda\) is.

These are a number of ways that we can initialize a model with uncertainty in some of the inputs.

An initial probabilistic belief may come from subjective judgment, or from previous observations or experiments.