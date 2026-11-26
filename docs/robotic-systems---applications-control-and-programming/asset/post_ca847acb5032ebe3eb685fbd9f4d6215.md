
\eta = (\epsilon_1, \epsilon_2, ..., \epsilon_t) (2)

The process of matching hypothesis to data is described in Section 2.1. The PSL learning process, where hypotheses are generated from a sequence of data, is described in Section 2.2. Finally, a discussion about parameters and configuration is found in Section 2.3.

### 2.1 Matching hypotheses

Given a sequence of sensory-motor events $\eta = (\epsilon_1, \epsilon_2, ..., \epsilon_t)$, a match $\alpha_i(h)$ of the rule is given by:

\alpha_i(h) : \bigwedge_{i=0}^{|h|-1} E_i^h(\epsilon_{t-i}) (3)

where $\wedge$ is implemented as a min-function. Hypotheses are grouped in fuzzy sets C whose membership value C (h) describes the confidence of h at time t:

C(h) = \frac{\sum_{k=\hat{h}^k}^t \alpha_k(h) \hat{E}^h(\epsilon_{t+1})}{\sum_{k=\hat{h}^k}^t \alpha_k(h)} (4)

$\hat{h}^k$ is the creation time of h or 1 if h existed prior to training. Each C represents a context and can be used to implement a specific behavior or part of a behavior. The responsibility signal $\lambda_t(C)$ is used to control which behavior that is active at a specific time. The combined confidence value $\bar{C}_t(h)$ is a weighted sum over all C:

\bar{C}_t(h) = \frac{\sum_{C} C(h) \lambda_t(C)}{\sum_{C} \lambda_t(C)} (5)

$\bar{C}_t$ can be seen as a fuzzy set representing the active context at time t. Hypotheses contribute to a prediction in proportion to their membership in $\bar{C}$ and the match set M. M is defined in three steps. First, the best matching hypotheses for each $\hat{E}$ is selected:

M = \{ h | \alpha(h) \ge \alpha(h') \text{ for all } \{h' | \hat{E}^{h'} = \hat{E}^h\} \} (6)

The longest $h \in M$ for each RHS is selected:

\bar{M} = \{ h | |h| \ge |h'| \text{ for all } \{h' \in M | \hat{E}^{h'} = \hat{E}^h\} \} (7)

Finally, the match set $\hat{M}(h)$ is defined as:

\hat{M}(h) = \begin{cases} \alpha(h)\hat{C}(h) & h \in \bar{M} \\ 0 & \text{otherwise} \end{cases} (8)

The aggregated prediction $\hat{E} (\epsilon_{t+1})$ is computed using the Larsen method (e.g. Fullér, 1995):

\(\hat{E} \left( \epsilon_{t+1} \right) : \vee_h E_h \left( \epsilon_{t+1} \right) \hat{M} \left( h \right)\) (9)

\(\hat{E}\) is converted to crisp values using a squared center of sum defuzzification:

\(\hat{\epsilon} = \frac{\sum_e e \hat{E} \left( e \right)^2}{\sum_e \hat{E} \left( e \right)^2}\) (10)

The amount of entropy in \(\hat{M}\) also bears information about how reliable a specific prediction is, referred to as the trust \(\hat{\epsilon}\):

\(\hat{\epsilon} \left( \hat{M} \right) = \begin{cases} 0 & \hat{M} = \varnothing \\ \exp \left[ \hat{M} \left( h \right) \log_2 \left( \hat{M} \left( h \right) \right) \right] & otherwise \end{cases}\) (11)

The trust is important since it allows a controller to evaluate when to rely on PSL, and when to choose an alternate control method. The proportion of time steps in \(\eta\) for which \(\hat{\epsilon} > 0\) and PSL is able to produce a prediction is referred to as the coverage \(\phi(\eta)\):

\(\phi \left( \eta \right) = \frac{\sum_{i=1}^t \begin{cases} 1 & \hat{\epsilon}_i > 0 \\ 0 & otherwise \end{cases}}{t}\) (12)

### 2.2 Generating hypotheses

Hypotheses can be generated from a sequence of sensory-motor events \(\eta\). During training, PSL continuously makes predictions and creates new hypotheses when no matching hypothesis produces the correct prediction \(\hat{E}\). The exact training procedure is described in Algorithm 0.1. For example, consider the event sequence \(\eta = abcabcabcc\). Let \(t = 1\). PSL will search for a hypothesis with body matching \(a\). Initially, the context set \(C\) is empty and consequently PSL will create a new hypothesis \(\left( a \right) \Rightarrow b\) which is added to C with confidence 1, denoted \(C \left( a \Rightarrow b \right) = 1\). The same procedure will be executed at \(t = 2\) and \(t = 3\) such that \(C \left( b \Rightarrow c \right) = 1\) and \(C \left( c \Rightarrow c \right) = 1\). At \(t = 4\), PSL will find a matching hypothesis \(\left( c \right) \Rightarrow c\) producing the wrong prediction \(c\). Consequently, a new hypothesis \(\left( c \right) \Rightarrow a\) is created and confidences are updated such that \(C \left( \left( c \right) \Rightarrow c \right) = 0.5\) and \(C \left( \left( c \right) \Rightarrow a \right) = 1\). The new hypothesis receives a higher confidence since confidence values are calculated from the creation time of the hypothesis (Equation 4). The predictions at \(t = 5\) and \(t = 6\) will be correct and no new hypotheses are created. At \(t = 7\), both \(\left( c \right) \Rightarrow a\) and \(\left( c \right) \Rightarrow c\) will contribute to the prediction \(\hat{E}\). Since the confidence of \(\left( c \right) \Rightarrow a\) is higher than that of \(\left( c \right) \Rightarrow c\), \(\hat{E}\) will defuzzify towards \(a\), producing the wrong prediction (Equation 10). As a result, PSL creates a new hypothesis \(\left( b, c \right) \Rightarrow c\). Similarly, \(\left( c, c \right) \Rightarrow a\) will be created at \(t = 8\). PSL is now able to predict all elements in the sequence perfectly and no new hypotheses are created. Source code from the implementation used in the present work is available online (Billing, 2011).

### Algorithm 0.1 Predictive Sequence Learning (PSL)

```
Require: \(\psi = (e_1 e_2 \dots e_T)\) where \(T\) denotes the length of the training set
Require: \(\hat{\alpha}\) is the precision constant, see text
1: let \(t \leftarrow 1\)
2: let \(\eta = (e_1, e_2, \dots, e_t)\)
3: let \(C \leftarrow \varnothing\)
4: let \(\hat{E}\) as Eq. 9
5: let \(\hat{E}_{(t+1)} < \hat{\alpha}\) then
6: let \(h_{new} = CreateHypothesis(\eta, C)\) as defined by Algorithm 0.2
7: \(C_{(h_{new})} \leftarrow 1\)
8: end if
9: Update confidences \(C(h)\) as defined by Equation 4
10: set \(t = t + 1\)
11: if \(t < T\) then
12: goto 2
13: end if
```

### Algorithm 0.2 CreateHypothesis

```
Require: \(\eta = (e_1, e_2, \dots, e_t)\)
Require: \(C : h \rightarrow [0, 1]\)
Require: \(\alpha\) as defined by Eq. 3
1: let \(\hat{M}(h)\) as Eq. 8
2: let \(\hat{M} = \int_{[h]} E^{\hat{\alpha}}(e_{t+1}) \geq \hat{\alpha} \wedge \hat{M}(h) > 0 \}\) where \(\hat{\alpha}\) is the precision constant, see Section 2.3
3: if \(\hat{M} = \varnothing\) then
4: let \(E^*\) be a new membership function with center \(e_t\) and base \(\epsilon\)
5: return \(h_{new} : (Y_t \in E^*) \Rightarrow Y_{t+1} \text{ is } \hat{E}\)
6: else
7: let \(\hat{h} \in \hat{M}\)
8: if \(C(\hat{h}) = 1\) then
9: return null
10: else
11: let \(E^*\) be a new membership function with center \(e_{t-|\hat{h}|}\) and base \(\epsilon\)
12: return \(h_{new} : (Y_{t-|\hat{h}|} \text{ is } E^*, Y_{t-|\hat{h}|+1} \text{ is } E^{\hat{E}}_{|\hat{h}|-1}, \dots Y_t \text{ is } E^{\hat{E}}_0) \Rightarrow Y_{t+1} \text{ is } \hat{E}\)
13: end if
14: end if
```

### 2.3 Parameters and task specific configuration

A clear description of parameters is important for any learning algorithm. Parameters always introduce the risk that the learning algorithm is tuned towards the evaluated task, producing better results than it would in the general case. We have therefore strived towards limiting the number of parameters of PSL. The original design of PSL was completely parameter free, with the exception that continuous data was discretized using some discretization method. The version of PSL proposed here can be seen as a generalization of the original algorithm (Billing et al., 2011) where the width ε of the membership function E determines the discretization resolution. In addition, a second parameter is introduced, referred to as the precision constant \(\hat{\alpha}\). \(\hat{\alpha}\) is in fuzzy logic terminology an α-cut, i.e., thresholds over the fuzzy membership function ε in the interval [0, 1] (Klir & Yuan, 1995). ε controls how generally FPSL matches hypotheses. A high ε makes the algorithm crisp but typically increases the precision of predictions when a match is found. Contrary, a low ε reduces the risk that FPSL reaches unobserved states at the cost of a decreased prediction performance. The high value of ε can be compared to a fine resolution data discretization for the previous version of PSL. \(\hat{\alpha}\) is only used during learning, controlling how exact a specific \(\hat{E}\) has to be before a new hypothesis with a different \(\hat{E}\) is created. A large \(\hat{\alpha}\) reduces prediction error but typically results in more hypotheses being created during learning. Both ε and \(\hat{\alpha}\) controls the tolerance to random variations in the data and can be decided based on how exact we desire that FPSL should model the data. Small ε in combination with large \(\hat{\alpha}\) will result in a model that closely fits the training data, typically producing small prediction errors but also a low coverage.

## 3. Evaluation

Two tests were performed to evaluate the performance of FPSL and compare it to the previous version. A simulated Robosapien Kompai robot (Robosoft, 2011) was used in the Microsoft RDS simulation environment (Microsoft, 2011). The 270 degree laser scanner of the Kompai was used as sensor data and the robot was controlled by setting linear and angular speeds. Demonstrations were performed via tele-operation using a joypad, while sensor and motor data were recorded with a temporal resolution of 20 Hz. The dimensionality of the laser scanner was reduced to 20 dimensions using an average filter. Angular and linear speeds were however fed directly into PSL. The first test (Section 3.1) was designed to compare FPSL and DPSL as prediction algorithms, using sensor data from the simulated robot. The second test (Section 3.2) demonstrates the use of FPSL as a method for LfD.

### 3.1 Sensor prediction

The two versions of PSL were compared using a series of tests of prediction performance. Even though DPSL and FPSL are similar in many ways, a comparison is not trivial since DPSL works on discrete data whereas FPSL uses continuous data. Prediction performance of DPSL will hence depend on how the data is discretized while the performance of FPSL depends on the parameters ε and \(\hat{\alpha}\). To capture the prediction performance of the two algorithms using different configurations, a series of tests were designed. 10 discretization levels were chosen, ranging from a fine resolution where DPSL could only produce predictions on a few samples in the test set, to a low resolution where DPSL rarely met unobserved states. Laser readings were discretized
