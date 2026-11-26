away. But in the end, this is where you store all the information you need to model your system from time \( t \) onward.

**Decision variables** - Different communities use different notations for decision, such as \( a_t \) for a (typically discrete) action or \( u_t \) for a (typically continuous) control in engineering. We use \( x_t \) as our default since it is widely used by the math programming community.

Decisions may be binary (e.g. for modeling whether to sell an asset or not, or for A/B testing of different web designs), discrete (e.g. choice of drug, which product to advertise), continuous (prices, temperatures, concentrations), vectors (discrete or continuous such as allocations of blood supplies among hospitals), and categorical (e.g. what features to highlight in a product advertisement). We note that entire fields of research are sometimes distinguished by the nature of the decision variable.

We assume that decisions are made with a policy, which we might denote \( X^\pi(S_t) \) if we use \( x_t \) as our decision. We assume that a decision \( x_t = X^\pi(S_t) \) is feasible at time \( t \), which means \( x_t \in \mathcal{X}_t \) for some set (or region) \( \mathcal{X}_t \), which may depend on \( S_t \).

We let \(\pi\) carry the information about the type of function \( f \in \mathcal{F} \) (for example, a linear model with specific explanatory variables, or a particular nonlinear model), and any tunable parameters \( \theta \in \Theta^f \).

**Exogenous information** - We let \( W_{t+1} \) be any new information that first becomes known at time \( t+1 \) (that is, between time \( t \) and \( t+1 \)), where the source of the information is from outside of our system (which is why it is "exogenous"). When modeling specific variables, we use "hats" to indicate exogenous information. Thus, \( \hat{D}_{t+1} \) could be the demand that arises between time \( t \) and \( t+1 \), or we could let \( \hat{p}_{t+1} \) be the change in the price between time \( t \) and \( t+1 \).

The exogenous information process may be stationary or nonstationary, purely exogenous or state (and possibly action) dependent (if we decide to sell a lot of stock, it could push prices down).