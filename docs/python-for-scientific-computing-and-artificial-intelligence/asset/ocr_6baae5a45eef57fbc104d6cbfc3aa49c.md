![](bbox=[0.11, 0.08, 0.89, 0.3])

Figure 10.1 (a) A simple series resistor-inductor-capacitor (RLC) circuit. (b) The current in the circuit for equation (10.1) with i(0) = di/dt(0) = 0, R = 5 (Ω), L = 1 H, C = 1/6 F and the applied voltage is dE/dt = 10 cos(t) volts.

have applications in tuning, filtering (low-pass, high-pass, band-pass, band-stop), and can act as oscillators, voltage multipliers and pulse discharge circuits, for example. The differential equation used to model a simple series RLC circuit as depicted in Figure 10.1(a) is given by

L d²i/dt² + R di/dt + i/C = dE/dt, (10.1)

where i(t) is current, RLC give resistance, inductance and capacitance, respectively, and E is the electromotive force (voltage source).

Example 10.1.1. Given that R = 5 ohms (Ω), L = 1 henry (H), C = 1/6 farads (F), the applied electromotive force (EMF) is dE/dt = 10 cos(t) volts, and i(0) = di/dt(0) = 0, in equation (10.1), use Python to solve the ODE and plot a solution curve for the current in the circuit.

Solution. Program.10a.py, is used to solve the ODE (10.1), and plots a solution curve as shown in Figure 10.1(b). Note the use of ggplot to give a grid plot so it looks like the output on an oscilloscope.

```
# Program_10a.py: Current in a Resistor-Inductor-Capacitor circuit.
from sympy import symbols , diff , Eq , Function , dsolve , cos , plot
from matplotlib.pyplot import style
t=symbols("t")
i=symbols("i",cls=Function)
deqn1=Eq(i(t).diff(t,t) + 5*i(t).diff(t) + 6*i(t), 10*cos(t))
odesol1=dsolve(deqn1, i(t),ics={i(0): 0, diff(i(t), t).subs(t,0): 0})
print("i(t)=",odesol1.rhs)
```