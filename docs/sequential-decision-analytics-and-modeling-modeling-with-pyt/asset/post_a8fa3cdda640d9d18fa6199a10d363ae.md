
We note that this is a direct lookahead approximation (DLA) class of policy.

Value of information policies are quite powerful. They are harder to compute, but do not have any tunable parameters. Imagine, for example, doing this computation when there is more than two outcomes. For example, if we had not made our simplification of holding $R^n$ constant, we would have to recognize that this state variable is also changing.

We note only in passing that we have run many comparisons of different learning policies, and the one-step lookahead value of information often works quite well. We used this setting because it made the derivations much simpler.

A word of caution is in order. Learning problems where the outcome is 0 or 1 are problems where a single experiment provides very little information. Instead, it is better to assume that we make our decision (that is, set the bid) and then observe it for, say, $M$ auctions. This means that $\bar{K}^{n,n+1}$ might now be a number between 0 and $M$. The number $M$ becomes a tunable parameter, and the calculations just became a little more complex (we have to sum over $M+1$ realizations rather than just two), but this approach can work quite well.

## 12.5 Extension: Customers with simple attributes

Assume that we know the location of a customer down to a region or the nearest major city, which we designate by $L$. If we think that the behavior of each region is different, we could index $\theta$ by $\theta_\ell$ if the customer is from location $L = \ell$. This means that if there are 1,000 locations, then we have to estimate 1,000 models, which means 1,000 values of $\theta$ ($\theta^{const}, \theta^{bid}$).

An alternative approach would be to specify a model of the form

$Prob^n[K^{n+1}=1|\theta] = \frac{e^{U(x,L|\theta)}}{1+e^{U(x,L|\theta)}}. \quad (12.9)$

where we are now going to use as our utility function

$U(x, L|\theta) = \theta^{const} + \theta^{bid}x + \sum_{\ell=1}^L \theta_\ell^{loc} I_{\ell=L}.$

This is a more compact model because we now assume that the constant term \(\theta^{const}\) and bid coefficient \(\theta^{bid}\) do not depend on the location. Instead, we are just adding a shift \(\theta_\ell^{loc}\). So, we still have 1,000 parameters to estimate (the location coefficients), but before we had 2,000 parameters to estimate - \(\theta_\ell^{const}\) and \(\theta_\ell^{bid}\) for each location \(\ell \in \{1, ..., L\}\).

## 12.6 What did we learn?

- This is another pure learning problem (our diabetes problem in Chapter 4 was a pure learning problem) but this time we are using a nonlinear belief model, with a sampled model for the unknown parameter \(\theta\) that determines the response to price.
- The transition function includes the Bayesian updating of the beliefs about the probabilities \(p_k^l\) that the unknown parameter \(\theta\) is equal to a specific value \(\theta_k\).
- There are three forms of uncertainty: whether someone will click on an ad given the bid price; the revenue earned from clicking on the ad (for example, did the customer purchase the product), and the uncertainty about the market response captured by the unknown parameter \(\theta\).
- We illustrate a pure exploitation policy, an excitation policy (which simply randomizes the recommended price from the exploitation policy), and a knowledge gradient policy that maximizes the value of information.

## 12.7 Exercises

### Review questions

- 12.1 — What probabilistic model is assumed for the random variable \(K^n\) giving whether a customer clicked on the ad or not?
- 12.2 — What probabilistic model did we assume for the unknown (and therefore uncertain) parameter vector \(\theta\)?
- 12.3 — What probability distribution did we assume for the revenue \(\bar{r}^{n+1}\) we receive when the customer clicks on an ad?
- 12.4 — Give the equation numbers of the equations that make up the transition function.
- 12.5 — What probabilistic information is in the initial state \(S^0\)?
- 12.6 — What is accomplished by adding the noise term \(\varepsilon(\rho)\) to create the excitation policy? What specific parameter(s) does this help us identify?
- 12.7 — Describe in words the logic behind the value of information policy. What is the value if learning whether or not a customer clicks on an ad does not change what we are going to bid?

### Problem solving questions

12.8 — Recommender system part I - Belief model - You are going to help design a recommender system that recommends products to advertise when a customer is scrolling through a website. Since the customer has to sign in, we can identify the \(n^{th}\) customer by a vector of attributes \(a = a^n\) that includes:

- \(a_1 = \text{Gender (2 types).}\)
- \(a_2 = \text{Age range (0 – 10, 11 – 20, ..., 70 – 100) (8 types).}\)
- \(a_3 = \text{Device type (smartphone, laptop, tablet) (3 types).}\)
- \(a_4 = \text{Region (200).}\)
- \(a_5 = \text{Unique ID (email address) (100 million).}\)

Imagine that we are recommending text articles. Assume that the article we recommend for the \(n^{th}\) customer has attributes \(b = b^n\) that includes:

- \(b_1 = \text{News, sports, arts, business, cooking, real-estate (6 types).}\)
- \(b_2 = \text{Subcategory: if news, then international, national (by country), regional (region within a country); if sports, then by sport, and then by team (or athlete); and so on (a total of 500).}\)
- \(b_3 = \text{Source (website, newspaper, ...) (5 sources).}\)
- \(b_4 = \text{Author (2,000).}\)
- \(b_5 = \text{Unique ID for article (6 million).}\)

We would like to estimate:

$P(b^n|a^n) = \text{Probability that the } n^{th} \text{ customer with attribute } a^n \text{ clicks on the link of an article to attribute } b^n.$

When customer $a^n$ arrives, we are going to assume that we have to choose a news article from a set $\mathcal{B}^n$, which is the set of articles available when the $n^{th}$ customer arrives (this set changes over time). We would like to choose an article with attribute $b \in \mathcal{B}^n$ that maximizes the probability that our customer will click on this news article. Our policy has to choose a particular article with attribute $b^n$.

Ideally, we want $P(b_2^n|a_2^n)$ which is the probability that user $a_2^n$ would select article $b_2^n$, but there are too many users and too many articles to get reasonable estimates of this probability. If we only consider the elements $a_1, a_2, a_3$ and $a_4$, there would be 9,600 combinations, with an average of approximately 10,000 people for each of these first four elements. Below, we are going to assume we just use $a_1$ and $a_2$, which means 16 types of people.

We are going to create a set of features $\mathcal{F}$ which are constructed from the elements of $a$ and $b$ that we wish to consider. We are just going to use the elements $\{a_1, a_2, b_1, b_2, b_3\}$ from which we are going to construct a set of feature variables $\phi_f(a, b), f \in \mathcal{F}$. Since these five elements are all categorical, the most elementary features are indicator variables. For example, for the gender attribute $a_1$ we have two genders from which we create two features:

$\phi_{male}(a) = \begin{cases} 1 & \text{If } a_1 = male, \ 0 & \text{Otherwise.} \end{cases}$

$\phi_{female}(a) = \begin{cases} 1 & \text{If } a_1 = female, \ 0 & \text{Otherwise.} \end{cases}$

If we restrict ourselves to these elementary features, we would have one feature for each possible value for each element of the attributes $a_1, a_2, b_1, b_2, b_3$.

Our process begins when the first customer logs in with attribute vector $a^1$, at which point we have to decide the attributes of an article $b^1$ to display to this user, and then observe $Y^1$, where $Y^1 = 1$ if the customer clicks on the article or 0 otherwise. This information is used to create an updated state $S^1$, after which we observe customer $a^2$.

If \(a^n\) is the attributes of the \(n^{th}\) customer, then our decision is to choose \(b^n\) using what we know, which we designate by \(S^n\). Our goal is to model this problem and design a policy \(B^\pi(S^n)\) that determines \(b^n\). Our first challenge is to develop a belief model:

- a) If we use a lookup table belief model for \(P(b|a)\) using the attributes \(\{a_1, a_2, b_1, b_2, b_3\}\), how many parameters are we trying to estimate?
- b) Instead, consider using a logistic regression. First define a utility function

\(U(a, b|\theta) = \sum_{f \in \mathcal{F}} \theta_f \phi_f(b|a), \quad (12.10)\)

where \(\mathcal{F}\) is the set of elementary features that we can construct from the elements \(\{a_1, a_2, b_1, b_2, b_3\}\). Now create a logistic regression model for the probability of clicking on an article using

\(P(Y=1|a, b, \theta) = \frac{e^{U(a,b|\theta)}}{1 + e^{U(a,b|\theta)}}. \quad (12.11)\)

What is the dimensionality of the vector \(\theta\) assuming that we just use elementary indicator variables?
- c) Recognizing that the number of parameters in the parametric model in part (b) is much smaller than the number of parameters in the lookup table model in part (a), why would anyone use a lookup table belief model instead of a parametric model such as the logistic regression? Discuss the pros and cons of each type of belief model.
- d) We now need to estimate \(\theta\). Assume we generate a sample of possible values of the vector \(\theta\) which we represent as \(\{\theta_1, \dots, \theta_k, \dots, \theta_K\}\), where each \(\theta_k\) is a vector with element \(\theta_{kf}, f \in \mathcal{F}\). Start with the prior probability \(p_k^0 = 1/K\). Next assume that we observe the attributes of the first customer \(a^1\), and then we make the decision to display an article with attribute \(b^1\) (this is our decision variable). Assuming you know \(p_k^0\), write out Bayes theorem to compute \(p_k^{n+1}\) after observing a customer with attribute \(a^{n+1}\), and then choosing an article with attribute \(b^{n+1}\) after which you observe the outcome \(Y^{n+1} = 1\).
