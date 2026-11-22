parameters, \(\alpha\) and \(\pi\), are calculated. Examining the two sets of optimality conditions, we see that

\(\alpha = \min_{\{j \in J\}} \{G_j(\lambda_j) + \lambda_j G'_j(\lambda_j)\}\)
s.t. \(\lambda_j(G_j(\lambda_j) + \lambda_j G'_j(\lambda_j) - \alpha) = 0, \ j \in J,\)
\(\sum_{j \in J} \lambda_j = \lambda,\)
\(\lambda_j \ge 0, \ j \in J,\)

whereas (when, as we are now assuming, \(\delta_j = 0\) for all \(j\))

\(\pi = \min_{\{j \in J\}} \{G_j(\lambda_j)\}\)
s.t. \(\lambda_j(G_j(\lambda_j) - \pi) = 0, \ j \in J,\)
\(\sum_{j \in J} \lambda_j = \lambda,\)
\(\lambda_j \ge 0, \ j \in J.\)

For any given value of \(\lambda\), these formulations tell us how to allocate a total arrival rate of \(\lambda\) to the individual facilities under the socially optimal and the (toll-free) individually optimal solutions, respectively.

# Remark 3

Allocating a fixed total arrival among parallel facilities is an interesting problem in its own right, which we shall study presently (see Section 6.1.2.2 below). We introduced a special case of this problem in Chapter 1, in which each facility was an \(M/M/1\) queue and the waiting-cost function \(G_j(\lambda_j)\) was the same linear function at each facility. So the two formulations above are natural generalizations of this problem.

Our goal now is to show that \(\alpha \ge \pi\). Note that the two formulations differ only in the presence of the extra term, \(\lambda_j G'_j(\lambda_j)\) (the external effect), in the minimand and the complementary-slackness condition in the socially optimal formulation. This term is always nonnegative, since the waiting-cost function, \(G_j(\lambda_j)\), is nondecreasing. This observation makes it intuitively plausible that \(\alpha \ge \pi\).

Following the above intuition, let us consider two individually optimal allocations, for a fixed total arrival rate \(\lambda\). The waiting-cost functions in the first allocation are \(G_j(\lambda_j), j \in J\). In the second allocation, the waiting-cost functions are \(\tilde{G}_j(\lambda_j), j \in J\). We assume that \(\tilde{G}_j(\lambda_j) \ge G_j(\lambda_j)\), for all \(\lambda_j \ge 0, j \in J\). Let \(\pi(\lambda)\) denote the full price of admission for the problem with waiting-cost functions \(G_j(\lambda_j), j \in J\). The full price, \(\pi(\lambda)\), for the former problem may be found by solving the following mathematical program (denoted Problem (P)):

\(\pi = \min_{\{j \in J\}} \{G_j(\lambda_j)\}\)
(P) s.t. \(\lambda_j(G_j(\lambda_j) - \pi) = 0, \ j \in J,\)