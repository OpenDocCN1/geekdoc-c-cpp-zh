So we have :

Pr(C_j \text{ is satisfied})
= 1 - \prod_{i=1}^k (1 - \hat{y}_i^*)
\ge 1 - (1 - \frac{\sum \hat{y}_i^*}{k})^k
\ge 1 - (1 - \frac{\sum \hat{z}_i^*}{k})^k \text{ since } \hat{y}_1^* + \dots + \hat{y}_k^* \ge \sum \hat{z}_i^*

Let f(x) = 1 - (1 - \frac{x}{k})^k

f''(x) < 0
so f(x) is concave

![](bbox=[0.73, 0.5, 0.98, 0.68])

hence to show f(x) \ge p_k x \text{ for all } x \in [0, 1]

we just need to check for x=0 & x=1:

x=0: f(x) = 1 - (1 - \frac{0}{k})^k = 0 = p_k x \checkmark
x=1: f(x) = 1 - (1 - \frac{1}{k})^k = p_k x \checkmark