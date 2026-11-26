compute it. Later we show how to approximate it by running a series of simulations and taking an average, or by observing a process in the field.

The transition from the real problem (guided by the narrative) to the elements of the mathematical model is perhaps the most difficult step, as it often involves soliciting information from a non-technical source.

We note that we have presented the entire model without specifying how we make decisions, which is represented by the policy \(X^\pi(S_t)\). We call this “model first, then solve” and it represents a major departure from the vast literature that deals with sequential decision problems. It is hard to communicate how important it is to approach sequential decision problems in this way.

**Step 4.** The uncertainty model - This is how we model the different types of uncertainty. There are two ways of introducing uncertainty into our model: 1) Through the initial state \(S_0\) which might specify a probability distribution for uncertain parameters such as how a patient might respond to a drug or how the market might respond to price, and 2) through the exogenous information process \(W_1, ..., W_T\).

We have three ways of modeling the exogenous information process:

+   * Create a mathematical model of \(W_1, W_2, ..., W_T\).
+   * Use observations from history, such as past prices, sales, or weather events.
+   * Run the system in the field, observing \(W_t\) as they happen.

**Step 5.** Designing policies - Policies are functions, so we have to search for the best function. We do this by identifying two core strategies for designing policies:

+   * Search over a family of functions to find the one that works best, on average, over time.