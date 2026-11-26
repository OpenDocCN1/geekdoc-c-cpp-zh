for optimizing the objective function in (6.9) typically involve running simulations to get noisy observations of the function.

An obvious question is whether the use of a percentile different than \(\theta = 0.5\) would improve the results. Our experience is that this is true when there is a penalty for late arrivals (for example, we want to arrive for an appointment at 9am).

# 6.5 What did we learn?

+   • We showed how to model a dynamic network problem, where the estimates of costs evolve over time. This time, the state of the system is the location of the traveler along with the estimates of costs on every link in the network.
+   
+   • We introduced the idea of an approximate lookahead model, in this case a deterministic lookahead, which can be solved as a shortest path problem. Although this is an optimal solution, solving an approximate lookahead model, even optimally, is not an optimal policy.
+   
+   • We describe latent variables, which are dynamic variables (the costs on the links) that are held constant in the lookahead model (which is why they are no longer in the state variable).
+   
+   • We show how we can modify our deterministic lookahead into a parameterized deterministic lookahead. Instead of using the expected cost on each link, we might use the \(\theta\)-percentile so that we consider how bad a link might be. The parameter \(\theta\) has to be tuned, making this a hybrid of a deterministic lookahead approximation (a DLA policy) that is parameterized, which makes it a form of CFA policy, giving us a hybrid DLA/CFA policy.

# 6.6 Exercises

# Review questions

+   6.1 — Why couldn't we use the approximate dynamic programming methods of Chapter 5 to solve our dynamic problem?