going to review the different policies, and classify the policies we have seen into the four classes.

# 7.2.1 State variables, revisited

There is considerable confusion in the academic literature about what is meant by a state variable, as evidenced by the noticeable absence of definitions of what a state variable is in books on dynamic programming, stochastic programming, and reinforcement learning.

The only exception to this pattern, which really stands out, is the optimal control literature where definitions of state variables are quite common. In the controls community, a state variable is commonly defined as “all the information we need at time t to model a system from time t onward.” What is missing, however, is any description of precisely what information is needed to model the system from time t onward.

We define two versions of state variables (from Powell, 2022, Section 9.4):

# Definition 7.2.1. A state variable is:

+   a) Policy-dependent version - A function of history that, combined with the exogenous information (and a policy), is necessary and sufficient to compute the cost/contribution function, the decision function (the policy), and any information required by the transition function to model the information needed for the cost/contribution and decision functions.

+   b) Optimization version - A function of history that is necessary and sufficient to compute the cost/contribution function, the constraints, and any information required by the transition function to model the information needed for the cost/contribution function and the constraints.

We need the two versions since if we have a system where we have specified the structure of a policy, we need to be sure we include any information needed by the policy. For example, we may have an inventory problem, where we consider two policies: one that uses a forecast of