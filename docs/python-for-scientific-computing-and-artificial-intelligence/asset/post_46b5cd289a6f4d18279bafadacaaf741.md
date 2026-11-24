
![](img/ec6a40196ba6c0ab28d228afc7eab7d9_109_0.png)

Figure 6.5 Time series solutions for the Susceptible-Infected-Recovered (SIR) epidemic model (6.5).

## 6.4 HYSTERESIS IN SINGLE FIBER MUSCLE

In 2017, Ramos et al. investigated mice single fiber muscle under lengthening, holding, and shortening [4]. It was shown that there was hysteresis present in the system.

**Definition 6.4.1.** Hysteresis is the dependence of the state of a system on its history.

**Example 6.4.1.** Reproduce the results from the paper [4] to obtain Figure 20 from that paper.

**Solution.** The program to create the data for the fraction of muscle length against time, see Figure 6.6, is listed below. The program also solves Hill's ODEs giving Figure 6.7.

```python
# Program_6f.py: Hysteresis in Single Fiber Muscle.
# Create data for muscle model.
import numpy as np
import matplotlib.pyplot as plt
Length, a, b = 1200, 380*0.098, 0.325
F0 = a / 0.257     # Initial force.
vm, alpha, LSE0, k = F0*b/a, F0/0.1, 0.3, a/25

t = [0+0.01*i for i in range(1201)]   # Time.
A = [1.001+0.001*i for i in range(100)]
B = [1.099-0.001*i for i in range(100)]
C = np.ones(100).tolist()
D = [0.999-0.001*i for i in range(100)]
E = [0.901+0.001*i for i in range(100)]
F = np.ones(100).tolist()
G = [1.001+0.001*i for i in range(100)]
H = [1.099-0.001*i for i in range(100)]
HH = np.ones(100).tolist()
J = [0.999-0.001*i for i in range(100)]
K = [0.901+0.001*i for i in range(100)]
KK = np.ones(100).tolist()
L = A+B+C+D+E+F+G+H+HH+J+K+KK
plt.figure()
plt.plot(L)
plt.xlabel("Time (s)", fontsize=12)
plt.ylabel("Fraction of Muscle Length (L)", fontsize=12)
plt.tick_params(labelsize=12)
plt.show()
# Solve Hill's ODEs.
LSE = np.zeros(1200).tolist()   # Length series element.
LCE = np.zeros(1200).tolist()   # Length contractile element.
F = np.zeros(1201).tolist()
for i in range(1200):   # Hill's ODEs.
    LSE[i] = 0.3 + F[i]/alpha
    LCE[i] = L[i] - LSE[i]
    dt = t[i+1] - t[i]
    dL = L[i+1] - L[i]
    dF = alpha*((dL/dt)+b*((F0-F[i])/(a+F[i])))*dt
    F[i+1] = F[i] + dF
F = np.array(F)
FF = (F0/100)*np.random.randn(1201)
F = F + FF
F = F.tolist()
plt.figure()
plt.plot(L,F)
plt.xlabel("Fraction of Muscle Length", fontsize=12)
plt.ylabel("Force ($N/mm^2$)", fontsize=12)
plt.tick_params(labelsize=12)
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_110_0.png)

Figure 6.6 Data generated with Python. Time against fraction of muscle length (L).

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_110_1.png)

Figure 6.7 A graph of fraction of muscle length against force. The solution curve is showing hysteresis.

Figure 6.6 shows that the single fiber of muscle is lengthened (eccentric contraction) for \(0 \le t \le 200\) seconds, then held (isometric contraction) for \(200 \le t \le 300\) seconds, shortened (concentric contraction) for \(300 \le t \le 500\) seconds, and then held for \(500 \le t \le 600\) seconds. The cycle is repeated for \(600 \le t \le 1200\) seconds.

Figure 6.7 shows that the single fiber of muscle undergoes hysteresis as it is lengthened, held and shortened on a periodic cycle. The results from the mathematical model match very well with the results from experiment.

## EXERCISES

6.1 Blood cells in the body are continually being created and destroyed. Consider the blood-cell population model described by:

\(c_{n+1} = (1-a)c_n + bc_ne^{-sc_n}\),

where \(c_n\) is the blood cell count, \(0 < a \le 1\), and \(b, r, s > 0\). Assuming that \(b = 1.1 \times 10^6\), \(r = 8\) and \(s = 16\), show that there are (i) three fixed points, two stable and one unstable, when \(a = 0.2\), and (ii) three fixed points, two unstable and one stable, when \(a = 0.3\). For clinical examples, read the author's paper [2] on the analysis of a blood cell population model.

6.2 A predator-prey system is modeled using the differential equations:

\(\dot{x} = 4x - x^2 - xy, \quad \dot{y} = -y - y^2 + 3xy\),

where \(x(t)\) is the population of prey and \(y(t)\) is the population of predator. Determine the number and location of the critical points and plot a phase portrait with a number of solution curves of your choice. How would you describe the phase portrait in physical terms?

6.3 A simple SLIAR model of the spread of coronavirus in Manchester can be depicted by the compartmental model shown in Figure 6.8. For this model, \(\beta\) is the

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_112_0.png)

Figure 6.8 Compartmental model of the spread of coronavirus in Manchester. In this case \(\Phi = \beta(I_1 + I_2 + \xi(A_1 + A_2) + \eta L_2)\), is the force of infection, \(S\) is the susceptible population, \(L_1, L_2\) are latently infectious, \(I_1, I_2\) are infectious, \(A_1, A_2\) are asymptomatic, and \(R\) is the removed population.

transmission coefficient, \(\eta\) and \(\xi\), are the attenuation factors for transmission by incubating and asymptomatic cases, respectively, \(\pi\) denotes the split between infectious and asymptomatic individuals, and \(\epsilon\) and \(\gamma\), describe the rates at which incubation and infectiousness end, respectively.

- (a) Write down the differential equations that describe the model (see [1]).

- (b) Use Python, to plot time series solution curves given, \(\beta = 10^{-4}\), \(\eta = 0.2\), \(\xi = 0.1\), \(\pi = 0.1, \epsilon = 0.01\), \(\gamma = 0.15\), \(S(0) = 2, 700, 000\), \(I_1(0) = 1\), \(L_1(0) = L_2(0) = A_1(0) = A_2(0) = I_2(0) = R(0) = 0\) and \(0 \le t \le 1000\) days.

- (c) Determine the maximum values of \(I_1\) and \(A_1\).

6.4 Edit Programs 6f and 6g to show what happens if the single fiber muscle is simply lengthened and shortened without holding. Plot the fraction of muscle length against force.

Solutions to the Exercises may be found here:

https://drstephenlynch.github.io/webpages/Solutions_Section_2.html.

## FURTHER READING

- [1] Arino, J. and Portet, S. (2020). A simple model for COVID-19. Infect. Dis. Model. 5, 309–315.

- [2] Lynch, S. (2005). Analysis of a blood cell population model. Int. J. of Bifurcation and Chaos 15, 2311–2316.

- [3] May, R. (1976). Simple mathematical models with very complicated dynamics. Nature 261(5560), 459–467.

- [4] Ramos, J., Lynch, S., Jones, D.A. and Degens, H. (2017). Hysteresis in muscle (Feature article). Int. J. of Bifurcation and Chaos 27(5560) 1730003, 1–16.

- [5] Tanner, J.T. (1975). The stability and the intrinsic growth rates of prey and predator populations. Ecology 56, 855–867.

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_114_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Chemistry

Chemistry is the branch of science that deals with the properties, composition, and structure of elements and compounds, how they can change, and the energy that is released or absorbed when they change. The first example uses matrices and null-space vectors to determine the coefficients of balanced chemical-reaction equations. The second and third examples are taken from chemical kinetics, using differential equations to determine the amounts of reactants and products after a given time. The final example covers the common-ion effect in solubility for silver chloride in a potassium chloride solution.

### Aims and Objectives:

- To use Python to study examples in chemistry.

At the end of the chapter, the reader should be able to

- balance chemical-reaction equations;
- use numerical methods to solve problems in chemical kinetics;
- plot solubility curves for common ions;
- interpret the solutions in real-world terms.

## 7.1 BALANCING CHEMICAL-REACTION EQUATIONS

In 2010, Thorne [8] demonstrated an innovative approach using the matrix null-space method, that is applicable to all chemical-reaction equations. We will illustrate the method with the same simple example used by Thorne, and then show how the problem can be solved with the aid of Python. Consider the following chemical-reaction equation:

$x_1 \text{KI} + x_2 \text{KClO}_3 + x_3 \text{HCl} \rightleftharpoons x_4 \text{I}_2 + x_5 \text{H}_2\text{O} + x_6 \text{KCl}, \quad (7.1)$

where \(x_1\) to \(x_6\), are the coefficients to be found, with elemental constituents, K is potassium, I is iodine, O is oxygen, H is hydrogen and Cl is chlorine.
