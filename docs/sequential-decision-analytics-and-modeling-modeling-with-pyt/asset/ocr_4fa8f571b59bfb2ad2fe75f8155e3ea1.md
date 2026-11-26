An action by q on \( q' \) at time \( t \) may involve the movement of physical resources, but could also include sending information. The action by \( q \) on \( q' \) will arrive to \( q' \) as also an exogenous information process arriving to \( q' \) at time \( t + 1 \) (which is where any distortions would be captured), which we write as

\( W_{t+1,q,q'} = \text{information arriving to agent } q' \text{ at time } t + 1 \text{ from actions taken by agent } q \text{ (this can be information about resources or one involving the sending or sharing of information from } S_{tq}). \)

Finally, there will be times when agent \( q \) needs to create an estimate of something known by agent \( q' \). If we let \( S_{tq'} \) represent something known by agent \( q' \), we will let

\( \overleftarrow{S}_{t,q,q'} = \text{the estimate that agent } q \text{ creates of the information in } S_{tq'}. \)

# 11.2.2 State variables

The state variables for agents \( q = 1, ..., Q - 1 \) are:

+   \( R_{tq}^{inv} = \text{The inventory left over after iteration } t \text{ after delivering product to the upstream vendor for agent } q. \)
+   \( R_{tq}^{back} = \text{Backordered demand that has not yet been satisfied from inventory. } \)

The manufacturer agent \( q = Q \) is assumed to always have unlimited inventory.

In time we will learn that this is an incomplete statement of the state of the problem, but it is a good starting point.

# 11.2.3 Decision variables

Agent \( q \) has to make two decisions. The first (and most important) is how much to order from the downstream agent \( q + 1 \) which we write as

\( x_{tq,q+1}^{req} = \text{order placed by supplier } q \text{ to be passed to supplier } q + 1, \text{ made at the order instant in iteration } t, \text{ which will be received by } q + 1 \text{ to be filled in iteration } t + 1. \)