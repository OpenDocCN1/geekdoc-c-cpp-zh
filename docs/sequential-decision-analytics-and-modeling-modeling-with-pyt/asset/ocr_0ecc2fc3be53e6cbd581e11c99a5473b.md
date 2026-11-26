once they arrive at node \( N_{t+1} \) when making decision \( x \) (which determines \( N_{t+1} \)).

To write this more explicitly, assume that \( x_t \) sends us to node \( j \) (which means that \( x_{tij} = 1 \)), and when we arrive we see \( I_{t+1} = (\hat{c}_{t+1,j,k_1}, \hat{c}_{t+1,j,k_2}, \hat{c}_{t+1,j,k_3}) \). We learn these costs when we arrive to node \( j \) at time \( t+1 \), but they are random when we are at node \( i \) at time \( t \) thinking about what to do.

+   • The state space - Even if we assume that the costs \(\hat{c}_{t+1,j}\) are discrete, the state space just grew dramatically. Imagine that we have discretized costs into buckets of 20 values. If there are three links out of every node, our state space has grown from the number of nodes, to one that is \( 20 \times 20 \times 20 = 8,000 \) times larger.

To illustrate the challenge of computing the expectation, assume that each \(\hat{c}_{t+1,jk}\) can take on values \( c_1, c_2, \dots, c_L \) with probabilities \( p_{jk}(c_\ell) \). For example, \( c_1 \) might be 1 minute, \( c_2 \) might be 2 minutes, and so on. The probability \( p_{jk}(c_\ell) \) is the probability that \(\hat{c}_{t+1,jk} = c_\ell \).

Now assume that the decision \( x \) takes us to node \( j \), after which we face a choice of traveling over links \( (j, k_1) \), \( (j, k_2) \) or \( (j, k_3) \). We would compute our expectation using

```
\(\mathbb{E}\{V_{t+1}(S_{t+1})|S_t, x\} = \sum_{\ell_1=1}^L p_{jk_1}(c_{\ell_1}) \sum_{\ell_2=1}^L p_{jk_2}(c_{\ell_2}) \sum_{\ell_3=1}^L p_{jk_3}(c_{\ell_3}) \times V_{t+1}(S_{t+1} = (j, (c_{\ell_1}, c_{\ell_2}, c_{\ell_3}))).\) (5.13)
```

To put it bluntly, Equation (5.13) is pretty ugly. Those triple summations are going to be hard to compute.

Compounding the problem is the size of the state space. To use Bellman's equation in Equation (5.12) (or (5.2)), we have to compute \( V_t(S_t) \) for every possible state \( S_t \). When the state was just a node, that is not too bad, even if there are thousands (even tens of thousands) of nodes. However, adding the information variable \( I_t \) to the state makes the problem dramatically harder.

To see how quickly this grows the state space, imagine that there are 20 possible values of each cost variable \(\hat{c}_{tij}\). That means there are 8,000 possible values of \( I_t \). If our network has 10,000 nodes (that is, \( N_t \) can take