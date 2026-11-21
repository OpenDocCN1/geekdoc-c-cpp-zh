# 11.6 BOUNDS

Bounding methods can be, in some cases, a good tradeoff between cost and accuracy. For instance, working from Poincare's formula or from disjoint product sums, many ways of bounding different reliability metrics have been published. The results are irregular, depending strongly on the different metrics ($R_{s,t}$, $R_K$, all-terminal reliability), the irregularity being both on the cost and on the accuracy of the methods. Among many other papers, the reader can see for instance the recent works Brecht et al.11, Beichelt et al.9, Prekopa et al.39. The subject is extensively discussed in the monograph Colbourn14. See also Roberts et al.44. In the case of components having the same elementary reliability $r$ and considering the reliability as a polynomial in $r$, interesting results have been obtained by bounding its coefficients (see for instance Provan40).

In this paper, we want just to underline the good results obtained in the case of highly reliable systems when the list of mincuts of minimal size is available (see Colbourn14 and the references there for the construction of such a list). We follow the presentation made in Gerstbakh21. With the notation given in Section 11.2, we can write for a general coherent structure function $\Phi$,

\( 1 - R = \sum_{\mathcal{Z}|\Phi(\vec{z})=0} \text{Pr}(\vec{X} = \vec{z}). \)

Ordering the terms according to the number of failed lines and denoting by $c$ the *breadth* of the model, that is, the minimal size of a mincut, we obtain

\( 1 - R = \sum_{i=c}^{M} \sum_{\mathcal{Z}|\Phi(\vec{z})=0, |\mathcal{Z}(\vec{z})|=i} \text{Pr}(\vec{X} = \vec{z}). \)

Let us write $r_i = 1 - \epsilon \theta_i$, with, for instance, $\epsilon = 1 - \max_i \{r_i\}$ or $\epsilon = 1 - \min_i \{r_i\}$ (assume that, for all $i$, $0 < r_i < 1$). If for all $i$, $r_i \approx 1$, we have $\epsilon \approx 0$. Writing the unreliability $1 - R$ as a function of $\epsilon$ and considering its Taylor expansion in 0, we get

\( 1 - R = f(\vec{\theta}) \epsilon^c + O(\epsilon^{c+1}) \)

where $\vec{\theta} = (\theta_1, \dots, \theta_M)$ and

\( f(\vec{\theta}) = \sum_{\mathcal{Z}|\Phi(\vec{z})=0, |\mathcal{Z}(\vec{z})|=c} \prod_{i \in \mathcal{Z}(\vec{z})} \theta_i. \)