+   c) Now design a parameterized policy where you replace each forecast with one that is some number of standard deviations above (or below) the point forecast. Use three parameters, which you might designate \(\theta = (\theta^R, \theta^{urgent}, \theta^{elective})\). Write the problem of finding the best value for \(\theta\) as an optimization problem. Explain any assumptions you have to make in your formulation.

+   d) Your objective function in part (c) involves approximating an expectation. You can do this via simulation, where you would simulate a sample path \(\omega\) over a horizon of \(T\) time periods. What is meant by \(\omega\)?

+   e) Give the formulas for computing the mean and sample variance of the performance of a policy from \(L\) simulations using sample paths \(\omega^1, \dots, \omega^L\).

+   f) Assume that you represent the set of possible values of the vector \(\theta\) by the sample \(\theta^1, \dots, \theta^K\). Describe a search method using interval estimation parameterized by \(\lambda^{IE}\) (in the book we used \(\theta^{IE}\), but this creates too many \(\theta\)’s). You will need to describe your belief model and how it is updated after each time you run a simulation using \(\theta = \theta^k\). Assume you have a budget of \(N\) simulations, and that \(\lambda^{IE}\) is known.

# Programming questions

These exercises use the Python module BloodManagement.1

13.10 — Our goal is to manage the assignment of different blood types to different patients, who are characterized first by their own blood type, and second by whether the surgery is urgent or elective. This exercise will have you working with two classes of policies: a myopic parametric cost function approximation, and a policy based on value function approximations. We are going to begin by assuming that you are just going to match different blood types to different demands. Blood is described by blood type (of which there are eight) and age, which will range from 0 to 2 weeks (3 week-old blood is discarded). Patients are described by blood