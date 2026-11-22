from which it follows that

\(\lambda_j(\alpha) = \begin{cases} 0 & , \text{if } \alpha \le c_j + 2\sqrt{h_j c_j / \lambda} \\ \lambda & , \text{if } \alpha > c_j + 2\sqrt{h_j c_j / \lambda} \end{cases} .\)

As a function of \(\lambda\), define

\(\alpha_k(\lambda) := c_k + 2\sqrt{h_k c_k / \lambda} , \quad k \in J ,\)

and

\(j(\lambda) := \arg \min_{\{k \in J\}} \alpha_k(\lambda) .\)

Then among all the facilities, \(k \in J\), facility \(j = j(\lambda)\) attains the minimum total cost when assigned the total arrival rate, \(\lambda\). That is, \(C_j(\lambda) = \min_{k \in J} C_k(\lambda)\), where

\(C_k(\lambda) := c_k \lambda + 2\sqrt{\lambda h_k c_k} = \lambda \alpha_k(\lambda) , \quad k \in J .\)

For a given \(\lambda\), let \(j = j(\lambda)\). The socially optimal arrival rates \(\lambda_k^*, k \in J\) are given by

\(\lambda_j^* = \lambda ; \quad \lambda_k^* = 0 , k \neq j .\)

The socially optimal service rates are

\(\mu_j^* = \mu_j(\lambda) = \lambda + \sqrt{\lambda h_j / c_j} ; \quad \mu_k^* = 0 , k \neq j .\)

How does the value of \(\lambda\) affect which facility is dominant? For a particular value of \(\lambda\), facility \(j\) dominates facility \(k\) if and only if \(\alpha_j < \alpha_k\). (Note that we are constraining dominance in a strict sense here.) It follows that

+   1. If \(c_j < c_k\) and \(h_j c_j < h_k c_k\), then facility \(j\) dominates facility \(k\) for all \(\lambda > 0\).

+   2. If \(c_j > c_k\) and \(h_j c_j < h_k c_k\), then

facility \(j\) dominates facility \(k\) for \(0 < \lambda < 4 \left( \frac{\sqrt{h_k c_k} - \sqrt{h_j c_j}}{c_j - c_k} \right)^2 ,\)

facility \(k\) dominates facility \(j\) for \(\lambda > 4 \left( \frac{\sqrt{h_k c_k} - \sqrt{h_j c_j}}{c_j - c_k} \right)^2 .\)

Figure 6.5 illustrates the dominance relations for three parallel facilities, with

\(c_1 = 10 , \quad h_1 = 90 ;\)
\(c_2 = 20 , \quad h_2 = 20 ;\)
\(c_3 = 30 , \quad h_3 = 30 .\)

# 6.3.2.3 Variable Total Arrival Rate: Facility Dominance

Now let us return to the social optimization problem in which the total arrival rate \(\lambda\) is variable. Throughout this section we again make Assumptions 1 and 2.