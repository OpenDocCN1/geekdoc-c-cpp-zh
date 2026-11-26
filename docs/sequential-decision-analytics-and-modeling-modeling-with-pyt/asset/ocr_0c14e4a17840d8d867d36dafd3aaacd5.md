If we update our estimates in this way, then it means that the vector of estimated travel times \(\bar{c}\) is varying dynamically, although we might only do update once each day, as opposed to within a trip. In our modeling framework, the vector of cost estimates \(\bar{c}\) are captured by the initial state \(S_0\). If we let \(n\) index the day of the trip, we would let \(\bar{c}^n\) be the cost estimates using the first \(n\) days of data, which is then held in the initial state \(S_0^n\) when planning for day \(n+1\).

# 5.4 Designing policies

Our “policy” for this deterministic problem is a function that maps the “state” (that is, what node we are at) to an action (which link we move over). We can solve this problem by optimizing the linear programming represented by Equations (5.4) - (5.8), which gives us the vector \(x_{ij}\) for all links \((i, j)\). We can think of this as a function where given the state (node \(i\)) we choose an action, which is the link \((i, j)\) for which \(x_{ij} = 1\). We can write this policy as a function \(X^\pi(S_t)\) using

\(X^\pi(S_t = N_t = i) = j \quad \text{if } x_{ij} = 1.\)

Alternatively, we can solve Bellman’s equation as we did initially for our deterministic shortest path problem using Equation (5.1). This gives us a value \(v_i\) which is the minimum travel cost from each node \(i\) to the destination node \(r\). Once these values are computed, we can make decisions using the following policy

\(X^\pi(i) = \arg\min_{j \in N_t^+} (\bar{c}_{ij} + v_j). \quad (5.9)\)

This means that our “stochastic” shortest path problem can be solved just as we solved our deterministic problem. Below in our extensions, we show that with a minor twist, the situation changes dramatically.

# 5.5 Policy evaluation

Policy evaluation for this problem is not required, because the policy is optimal. Although our link costs are stochastic, as long as we do not learn anything about the actual cost until after we make our decision, the