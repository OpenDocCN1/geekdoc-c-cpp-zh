
- d) What is the objective function? Assume that we can simulate the policy in a simulator.

- e) Create a parameterized cost function approximation that assigns the following costs to each decision:

- c^{urgent} = Penalty for not covering an urgent patient.
- c^{elective} = Penalty for not covering an elective patient.
- c^{discard} = Penalty for discarding blood that exceeds the age of 5 weeks.

As your policy, assume that you are going to minimize these costs at each time period. Treat the vector c = (c^{urgent}, c^{elective}, c^{discard}) as a set of tunable parameters. Describe how to optimize the vector c using a stochastic gradient algorithm. Be sure to give the equation for calculating the stochastic gradient.

## 13.8 — Blood management - Part II: Backward approximate dynamic programming.

We are now going to design a policy based on the idea of approximating the value function using backward approximate dynamic programming. This means that you have to specify a linear model to approximate V_t^\pi(S_t^\pi). The details of this model are not that important, but you might use something like

\overline{V_t^x}(S_t^\pi) = \bar{\theta}_{t0} + \sum_{age=0}^5 \theta_{t1,age} R_{t,age}^{urgent,x} + \sum_{age=0}^5 \theta_{t2,age} R_{t,age}^{elective,x}. (13.11)

For the purposes of this exercise, you can just write \overline{V_t^x}(S_t^\pi) = (\theta_t)^T \phi(S_t^\pi) where \theta_t is a column vector of coefficients and \phi(S_t^\pi) is a column vector of features.

- a) Define the post-decision state, and use this to write Bellman's equation to characterize an optimal policy. You will need to write an expression for the value V_t(S_t) of being in the pre-decision state S_t at time t in terms of the value V_t^x(S_t^x) of being in post-decision state S_t^x. You will then need to write an expression for V_t^\pi(S_t^\pi) in terms of V_{t+1}(S_{t+1}). Assume that units of blood are always integer.

- b) What is the dimensionality of the pre- and post-decision state variables? Do we care how large the state space is?

- c) Write out detailed pseudo-code that describes how to estimate the value function approximations for this problem over a finite horizon \(0, \dots, T\). Think of this as a programming exercise without the actual programming. It has to be detailed enough that you could hand it to a classmate in the course (and familiar with the material) who could then write the code.

- d) Write out the policy using your expression for the approximate value function.

## 13.9 — Blood management - Part III: Lookahead policy - This time, we are going to assume that we have rolling forecasts of supplies and demands. Let \(f_{tt'}^R\) be the forecast of blood donations at time \(t'\) made using what we know at time \(t\). Let \(f_{t, D}^{urgent}\) and \(f_{t, D}^{elective}\) be the forecasts of new urgent and elective demands arriving at time \(t'\) given what we know at time \(t\). Assume that forecasts are provided exogenously (that is, we do not have to model how the forecasts evolve from \(t\) to \(t+1\)). You may use

```
\(\begin{aligned} f_t^R &= (f_{tt'}^R)_{t'=t+1}^T, \\ f_{t, D}^{urgent} &= (f_{t, D}^{urgent})_{t'=t+1}^T, \\ f_{t, D}^{elective} &= (f_{t, D}^{elective})_{t'=t+1}^T, \\ f_t &= (f_t^R, f_{t, D}^{urgent}, f_{t, D}^{elective}). \end{aligned}\)
```

Let \(\sigma_{t'-t}^R\) be the standard deviation of the error between the actual donations \(\hat{R}_{tt'}\), which we assume is known based on past performance. We assume that this is purely a function of how far into the future we are planning, given by \(t' - t\). Similarly let \(\sigma_{t'-t}^{urgent}\) and \(\sigma_{t'-t}^{elective}\) be the standard deviations of the errors in the forecasts of new urgent and elective demands.

- a) Model the five elements of a sequential decision problem for this setting. You should be able to copy elements from one of the previous parts to this problem. Feel free to reference any equations by number you wish to re-use. The major change is the inclusion of the forecasts.

- b) Write out a DLA policy using a deterministic lookahead with forecasts as point estimates of any future donations and demands.

- c) Now design a parameterized policy where you replace each forecast with one that is some number of standard deviations above (or below) the point forecast. Use three parameters, which you might designate \(\theta = (\theta^R, \theta^{urgent}, \theta^{elective})\). Write the problem of finding the best value for \(\theta\) as an optimization problem. Explain any assumptions you have to make in your formulation.

- d) Your objective function in part (c) involves approximating an expectation. You can do this via simulation, where you would simulate a sample path \(\omega\) over a horizon of \(T\) time periods. What is meant by \(\omega\)?

- e) Give the formulas for computing the mean and sample variance of the performance of a policy from \(L\) simulations using sample paths \(\omega^1, \dots, \omega^L\).

- f) Assume that you represent the set of possible values of the vector \(\theta\) by the sample \(\theta^1, \dots, \theta^K\). Describe a search method using interval estimation parameterized by \(\lambda^{IE}\) (in the book we used \(\theta^{IE}\), but this creates too many \(\theta\)’s). You will need to describe your belief model and how it is updated after each time you run a simulation using \(\theta = \theta^k\). Assume you have a budget of \(N\) simulations, and that \(\lambda^{IE}\) is known.

## Programming questions

These exercises use the Python module BloodManagement.1

## 13.10 — Our goal is to manage the assignment of different blood types to different patients, who are characterized first by their own blood type, and second by whether the surgery is urgent or elective. This exercise will have you working with two classes of policies: a myopic parametric cost function approximation, and a policy based on value function approximations. We are going to begin by assuming that you are just going to match different blood types to different demands. Blood is described by blood type (of which there are eight) and age, which will range from 0 to 2 weeks (3 week-old blood is discarded). Patients are described by blood type and whether the surgery is urgent or elective. There are various bonuses and penalties that guide assignments. For example, there are positive bonuses for covering urgent patients (this is highest). There is also a bonus for matching blood types exactly (e.g. A-positive blood with an A-positive patient), and a penalty for discarding blood after it becomes too old.

If we ignore the impact of decisions now on the future, we have a simple linear program that matches supplies and demands, with costs given by this set of bonuses. The problem is that by ignoring the impact of decisions now on the future, we may find that we are not doing the best that we can. One issue that arises is when we use blood now for elective surgery, we are ignoring this might be useful to hold onto in case we run out of blood for urgent surgery later on. Alternatively, we may use O- blood now rather than hold it for the future when we might run out of other blood types.

Let \( R_{ta} \) be the supply of blood with attribute \( a \) for week \( t \), and let \( R_t = (R_{ta})_{a \in \mathcal{A}} \) where \( \mathcal{A} \) is the set of all the different blood attributes (blood type and age). Similarly let \( D_{tb} \) be the attributes of a patient where \( b \) captures the blood type and whether the surgery is urgent or elective, and let \( D_t = (D_{tb})_{b \in \mathcal{B}} \). The state of our system is \( S_t = (R_t, D_t) \). Now let \( \hat{R}_{t+1,a} \) be the number of units of blood with attribute \( a \) that were donated between weeks \( t \) and \( t+1 \). Similarly let \( \hat{D}_{t+1,b} \) be the number of new patient arrivals with attribute \( b \). We would write

\( W_{t+1} = (\hat{R}_{t+1,a}, \hat{D}_{t+1,b}) \).

Finally let \( \omega \) represent a sample path \( W_1(\omega), \dots, W_T(\omega) \) of donations and new patients over our \( T \)-week horizon. Assume that we have created a set of simulations of \( W_t \), and let \( \Omega = (\omega_1, \dots, \omega_N) \) be this set of sample realizations.

- a) How many dimensions does the state variable \( S_t \) have?

- b) Let \( X^*(S_t|\theta) \) be the result of solving the linear program given the state \( S_t \), where \( \theta \) is the vector of all the bonuses and penalties for different assignments. Let \( D_t^{urgent}(x_t) \) be the number of urgent patients that were covered given the decision vector \( x_t \), and let \( D_t^{elective}(x_t) \) be the number of elective patients that were covered.
