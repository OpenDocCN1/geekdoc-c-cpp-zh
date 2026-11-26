
## Problem solving questions

### 14.7
In Section 14.4, we wrote the full direct lookahead policy as

```
\(X^*(S_t) = \arg \max_{x_t \in \mathcal{X}} \left( C(S_t, x_t) + \mathbb{E}_{W_{t+1}} \left\{ \max_{\pi} \mathbb{E}_{W_{t+2}, \dots, W_T} \left\{ \sum_{t'=t+1}^T C(S_{t'}, X_\pi^\mu(S_{t'})) | S_{t+1} \right\} \middle| S_t, x_t \right\} \right).\)

(14.15)
```

If we could actually compute this, we would have an optimal policy. We are going to explore this policy, and then apply it to our clinical trial problem.

- a) Assume that each random variable \(W_{t+1}, \dots, W_T\) can only take outcomes 0 or 1. Next assume that the decision \(x_t, \dots, x_T\) can also take on just the values 0 or 1. The policy in Equation (14.15) can be illustrated as a decision tree. Draw the tree for the horizon \(t, t+1, t+2\).

- b) What is the structure of the policy \(X_\pi^\mu(S_{t'})\) represented by the decision tree in part (a)? Said differently, what type of policy is \(X_\pi^\mu(S_{t'})\) when given by a decision tree?

### 14.8
Since we generally cannot compute Equation (14.15), we have to replace the full lookahead model with an approximate lookahead model that we write as

```
\(X^{DLA}(S_t) = \arg \min_{x_t \in \mathcal{X}} \left( C(S_t, x_t) + \tilde{E}_{\tilde{W}_{t, t+1}} \left\{ \min_{\pi} \mathbb{E}_{\tilde{W}_{t, t+2}, \dots, \tilde{W}_{t, T}} \left\{ \sum_{t'=t+1}^T C(\tilde{S}_{t'}, \tilde{X}_t^\pi(\tilde{S}_{t'})) | \tilde{S}_{t, t+1} \right\} \middle| S_t, x_t \right\} \right).\)

(14.16)
```

where the dynamics of our approximate lookahead model are governed by

```
\(\tilde{S}_{t, t'+1} = S^M(\tilde{S}_{t, t'}, \tilde{X}_t^\pi(\tilde{S}_{t, t'}), \tilde{W}_{t, t'+1}).\)

(14.17)
```

- a) Imagine that our policy in the lookahead model is a parametric function such as “stop enrolling patients when \(\hat{p}_t\) falls outside of the range \([\hat{g}^{stop-low}, \hat{g}^{stop-high}]\)". For the purpose of this question, we can also replace the enrollment policy with a simple “enroll \(\hat{g}^{enroll}\) patients” (this would be a static parameter). We can write this function as \(X^*(\hat{S}_{t'})\) where \(\hat{\theta} = (\hat{g}^{stop-low}, \hat{g}^{stop-high}, \hat{g}^{enroll})\). How would you rewrite Equation (14.16) to reflect that the policy in the lookahead model is a parametric function?

- b) Part (a) implies that we have to find the best \(\hat{\theta}\) for a given state \(\hat{S}_{t,t+1}\) at time \(t\). This means that the optimal solution is actually a function \(\hat{\theta}_{t+1}(\hat{S}_{t,t+1})\). This would have to be computed given that we are in the simulated state \(\hat{S}_{t,t+1}\) in the approximate lookahead model.

In practice, finding the optimal policy each time we step forward seems complicated (and expensive), since we would have to stop and tune \(\hat{\theta}\) for any state \(\hat{S}_{t,t+1}\) that we land in.

Imagine now that we would like to simplify the process by finding just one \(\theta\) that we use for all times \(t\), and any state \(\hat{S}_{t,t+1}\). Write the optimization problem that you would have to solve to find this value of \(\theta\).

- c) What changes in Equations (14.16) and (14.17) if we replace the random variable \(\hat{W}_{t,t'+1}\) in the lookahead model with a point forecast \(f_{tt'}^W\)? Continue to assume that the policy is the parametric function we introduced in part (a).

- d) Describe the approximations made in the lookahead model B in Section 14.4.4 for the clinical trial problem.

## Programming questions

These exercises use the Python module ClinicalTrialsDriverScript.py.

### 14.9
Set the trial size to \(T = 50\), the lookahead horizon to \(H = 5\) and run a simulation of Model A. Record the stopping time and explain why the deterministic lookahead model yields the same number of new potential patients \(x_t^{enroll}\) at each time \(t\).

### 14.10
Now set the lookahead horizon to \( H = 50 \). Modify the module `ClinicalTrialsDriverScript.py` to include a for-loop and run 10 simulations (testing iterations) of Model B. Compute the average revenue over all simulations.

### 14.11
When choosing \(\theta^{stop} = (\theta^{stop-low}, \theta^{stop-high})\) for our PFA for determining when to stop, we usually choose a large enough \(\theta^{stop-high}\) to make sure the drug is successful. Conversely, we choose a large \(\theta^{stop-low}\) so that, if the true success rate of the drug is low, we stop the trial early before we lose too much money. However, we cannot make \(\theta^{stop-low}\) too high, or else we risk stopping the trial before we have enough information about the drug’s true success rate. Fix \(\theta^{stop-high} = 0.8\) and vary \(\theta^{stop-low}\) in the interval [0.77, 0.79], in increments of 0.005. For each resulting \((\theta^{stop-low}, \theta^{stop-high})\), run 5 simulations of Model B and compute the average revenue. Plot the resulting revenues against the values of \(\theta^{stop-low}\).

### 14.12
Models A and B each solve a lookahead problem in which at least one of the estimates \(\tilde{\lambda}_{tt'}\) and \(\tilde{p}_{tt'}\) is fixed at time \(t\) in the base model. Model C uses only the base model in the form of a hybrid policy search-VFA policy to model the process of learning both the enrollment rate \(\tilde{\lambda}_{tt'}\) and \(\tilde{p}_{tt'}\). However, we can create a lookahead version of Model C (called Model C Extension) in which the enrollments \(\tilde{R}_{t, \mu'+1}\) are generated from the truncated Poisson distribution with mean

\[
\tilde{R}_{t, \mu'+1} = [\tilde{\lambda}_t^{response} (\tilde{R}_{tt} + \tilde{x}_{tt}^{enroll})]
\]

and the distribution of \(\tilde{X}_{t, t'+1}\) is the same as in Model B. Your task is to implement the Model C Extension by adding the method `model_C_extension_value_fn` to the Python module `ClinicalTrialsPolicy.py`. The method uses the model C extension policy (which is already in the code), calls the `model_C_extension_value_fn` to compute the value function for the Bellman equation. To write the method `model_C_extension_value_fn`, copy the code from Model B `value_fn` and add an additional for-loop for the new enrollments in [0, x^enroll] in steps of x^enroll/10. Modify the step value and Bellman cost to account for the Model C Extension (hint: use the `trunc_probs` method). Set the trial size to \( T = 50 \), the lookahead horizon to \( H = 5 \) and run one simulation of Model C Extension. Report the stopping time and the revenue.

## Acknowledgments

Any proper acknowledgment of the work behind this book would recognize everyone who contributed to the graduate-level text, Reinforcement Learning and Stochastic Optimization: A unified framework for sequential decisions. There are simply too many people to list them all here, and I ask readers to check the Acknowledgments section in that book for my best effort at recognizing the efforts of so many who contributed to my understanding of sequential decision problems.

This said, I would like to recognize a few people who contributed to this book. First there was an enthusiastic group of interns who wrote all the Python modules that are used in the exercises for this book: Raluca Cobzaru, Andrei Grauer, Joy Hii, John Nguyen and Robert Raveanu.

Second I warmly acknowledge the efforts of Dr. Juliana Nascimento, who went through every line of this Python code, fixing bugs, cleaning the logic, and helping me write the problem sets that were based on these exercises.

Finally and most important was my undergraduate class, ORF 411: Sequential Decision Analytics and Modeling, that signed up for the course and participated in the first course specifically on “sequential decision analytics” taught anywhere. They helped me refine the lectures which can be found at https://tinyurl.com/RLSOcourses/ (scroll down to “Undergraduate/masters course in sequential decision analytics” for the slides).2

Warren B. Powell
Princeton, New Jersey
August, 2022

2The lectures are also available for download via http://dx.doi.org/10.1561/0200000103_supp
