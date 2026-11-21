
to try to find all possible spin modes; (ii) for each spin mode identified the most effective control action for spin recovery is sought. The vertical wind tunnel tests may be supplemented by free flight tests, with the aircraft model dropped from some altitude, for example from a helicopter; during the fall of the model the controls are actuated remotely to demonstrate spin recovery techniques. The spin recovery must be validated by flight tests in the real aircraft, usually fitted with two safety systems; (i) a large spin parachute with precursors to extract it, that virtually stops the aircraft in the air; (ii) the spin parachute is ejected, and if the engine has flamed-out a powerful in-flight starter relights the engines to fly away. A spin test starts at high altitude because of the rapid altitude loss, and is terminated by spin parachute deployment at a safety altitude sufficiently above the ground. Spin testing is the most dangerous flight testing and can subject the pilots to high accelerations, with ejection recommended before these become too high.

The control actions for spin recovery are not obvious: (i) a control surface deflection may be ineffective if the flow over its surface is already separated; (ii) the large amplitude motion couples the three axes of the aircraft, so that acting on one axis can affect the others. Thus it is not straightforward to: (i) find all spin modes; (ii) identify corrective actions for each of them. Besides the risk of loss of consciousness due to high accelerations there is also the risk of spatial disorientation due to prolonged rotations. The human sense of orientation comes from the otoliths in the inner ear that are set in motion by rotation of the body; after the human body stops rotating the otoliths still rotate three times. Thus a pilot may have succeeded in stopping the spin but still have the sensation that the rotation goes on, and the spatial disorientation may lead to continued use of the controls that could re-start the spin. The solution is to fix a point on the ground, and when its position is fixed the spin has ended. The most common spin is the vertical spin where the aircraft spirals nose down. The flat spin, where the aircraft rotates horizontally as it falls, can be the most dangerous because it generates eyeballs out accelerations that can affect vision. All efforts to detect spin modes and find recovery techniques for each of them do not exclude the possibility that a new, previously unknown spin mode appears later in regular service. This brief account of stall and spin shows that chaotic motions exist and can be quite difficult to master.

## 4.9 Competing Populations (Volterra 1931) and Limit Cycles

The theory of dynamical systems (chapter 4) applies not only to mechanical oscillators and electrical circuits (chapter 2), but also to a variety of other phenomena in the physical, biological, and social sciences and economics. An example is the problem of competing populations of predators and prey (subsection 4.9.1); it leads to a dynamical system that is not of gradient type but has a limit cycle (subsection 4.9.2). The existence of a limit cycle (subsection 4.9.3) is one aspect of the stability of orbits of non-linear dynamical systems (subsection 4.9.4) that can be deduced from the stability of the linear part using the Lyapunov theorem (section 9.3). The existence of a limit cycle (subsection 4.9.3) can be also addressed as one aspect of the location of singularities of dynamical systems (subsection 4.9.10), such as multipoles (subsection 4.9.9) or other special points. One method of location uses the index or winding number of a singularity (subsection 4.9.5) that can be extended to the point at infinity (subsection 4.9.7). The sum of the indices of singularities in the finite plane (also at infinity) provides the original (extended) form of the winding theorem [subsection 4.9.6 (4.9.8)].

### 4.9.1 Growth, Decay, and Mutual Interactions

The problem of competing populations can be formulated in several ways, one of which is (problem 148) the interaction of prey x (predators y): (i) assuming an unlimited supply of food, the population of prey x increases at a birth rate a if unaffected by the predators (4.467b); (ii) the population of predators y declines at a death rate c, unless they find food (4.467c):

a, b, c, d > 0: \quad \dot{x} = ax - bxy, \quad \dot{y} = -cy + dxy. \quad (4.467a-c)

and (iii) the encounters of prey and predator animals are proportional to the product of the two populations, and decrease (increase) the number of the former (latter) at a rate b (d) in (4.467b) [(4.468c)]. All the coefficients in the non-linear second-order dynamical system (4.467b, c) are positive (4.467a). The coupled system of non-linear differential equations (4.467b, c) may be solved: (i) cancelling the non-linear terms, multiplying (4.467b) [(4.467c)] by d (b) and adding (4.468a):

\dot{x}d + b\dot{y} = axd - bcy; \quad c\frac{\dot{x}}{x} + a\frac{\dot{y}}{y} = -bcy + axd, \quad (4.468a, b)

(ii) the linear terms on the r.h.s. are cancelled, multiplying (4.467b) [(4.467c)] by c/x (a/y) and adding (4.468b); (iii) the difference of (4.468a, b) separates the variables (4.469a):

\dot{x}\left(d - \frac{c}{x}\right) + \dot{y}\left(b - \frac{a}{y}\right) = 0; \quad \frac{\dot{y}}{\dot{x}} = \frac{-cy + dxy}{ax - bxy} = \frac{d - c/x}{-b + a/y}; \quad (4.469a, b)

(iv) the ratio of (4.467b, c) leads to the same result (4.469b) \equiv (4.469a); and (v) the integration of (4.469a) \equiv (4.469b) is immediate (4.470a):

xd + by - c \log x - a \log y = const \equiv \log E: \quad e^{xd} x^{-c} = Ee^{by} y^{-a}, \quad (4.470a, b)

and leads to (4.470b). Thus the autonomous non-linear differential system (4.476a–c) representing competing populations has (problem 148) solution (4.470b) where $E$ is constant. It is shown next (subsection 4.9.2) that the evolution of the two populations is periodic with a phase delay.

### 4.9.2 Coupled Oscillations with Phase Delay

The solution (4.470b) can be written (4.471a) in terms of the variables (4.471b) [(4.471c)]:

XY = E: \quad X = e^{xd} x^{-c}, \quad Y = e^{-by} y^{a}, \quad (4.471a-c)

whose: (i) first two derivatives are (4.472a, b) [(4.473a, b)]:

\frac{dX}{dx} = X \left( d - \frac{c}{x} \right), \quad \frac{d^2X}{dx^2} = \left( d - \frac{c}{x} \right)^2 X + \frac{c}{x^2} X; \quad (4.472a, b)
\frac{dY}{dy} = Y \left( \frac{a}{y} - b \right), \quad \frac{d^2Y}{dy^2} = \left( \frac{a}{y} - b \right)^2 Y - \frac{a}{y^2} Y; \quad (4.473a, b)

(ii) extrema are a minimum (4.474a–d) [maximum (4.475a–d)]:

x = \frac{c}{d}; \quad X' = 0, \quad X'' = \frac{d^2}{c} X > 0, \quad X_{\min} = X \left( \frac{c}{d} \right) = e^c \left( \frac{c}{d} \right)^{-c} = \left( \frac{ed}{c} \right)^c, \quad (4.474a-d)
y = \frac{a}{b}; \quad Y' = 0, \quad Y'' = -\frac{b^2}{a} Y < 0, \quad Y_{\max} = Y \left( \frac{a}{b} \right) = e^{-a} \left( \frac{a}{b} \right)^a = \left( \frac{a}{be} \right)^a; \quad (4.475a-d)

and (iii) also (4.471b) diverges [(4.471c) vanishes] both at the origin and infinity (4.476a, b) [(4.476c, d)]:

\lim_{x \to 0} X = \infty = \lim_{x \to \infty} X, \quad \lim_{y \to 0} Y = 0 = \lim_{y \to \infty} Y. \quad (4.476a-d)

This suggests the following method (Figure 4.32) to construct the integral curves: (i) the $(X, Y)$ axis are drawn in the third quadrant opposite to $y'(x)$, together with the characteristic curve that is the straight line (4.471a) through the origin; (ii) the function $X(x) \left[ Y(y) \right]$ is drawn in the fourth (second) quadrant noting (4.471b) [(4.471c)] that it has a minimum (4.474a–d) [maximum (4.475a–d)] and tends to infinity (4.476a, b) [zero (4.476c, d)]

![](img/2f28ef3b4818de10a3784331b7d186ff_261_0.png)

![](img/2f28ef3b4818de10a3784331b7d186ff_261_1.png)

FIGURE 4.32 An example of limit cycle oscillation is the case of competing populations, for example: (i) herbivorous animals x with an unlimited supply of food; (ii) carnivorous animals y that can only feed on the herbivorous. The limit cycle occurs (a) because: (i) when there are too many herbivorous they are easy to find and the carnivorous population increases; (b) a large carnivorous population cannot be sustained by a declining herbivorous population. Thus the carnivorous and herbivorous population decrease and increase in opposition with some time lag between the extrema (b).
