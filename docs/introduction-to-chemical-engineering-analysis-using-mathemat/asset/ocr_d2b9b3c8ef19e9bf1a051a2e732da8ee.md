# Transient PFR

The question arises as to how long it will take a reactor operated in the plug flow regime to reach a steady state for a specific set of reaction kinetics, volume, and flow rate. To solve this problem we need to solve both in time and in space. If the kinetics are simple, then we can solve the problem analytically, that is we can derive expression for the concentrations that are functions of time and position. But, often the kinetics are not straightforward and analytical solutions must be surrendered in favor of numerical solutions.

# Equations, initial conditions, and boundary conditions

Consider the following reaction and its occurrence in a transient PFR.

A + B --> D --> E

The first reaction takes place via second order kinetics, k1 Ca Cb, and the second is first order in D, k2 Cd. The concentrations of every species will be a function of both space and time:

C{i[z, t]}

The differential equations for the concentrations of each species are of the form shown for species A:

\(\frac{\partial C_a}{\partial t} = \frac{-q}{A} \frac{\partial C_a}{\partial z} - r_{A-}\)

We can write these as a set of equations for A, B, D, and E each of which are coupled through their concentrations. We also need four initial conditions for these concentrations. We can set the concentrations of A and B to their inlet values as if the tube were uniformly filled with them initially. For the two products, we can set each of them to zero at time zero at all z positions in the reactor. We do this as follows:

Creactant{z,0} == Creactant,o
Cproduct{z,0} == 0

For a partial differential equation, we also need to have a set of boundary conditions. The initial conditions are for the time differential and the boundary conditions arise for the spatial differential. The boundary conditions are analogous to initial conditions. The boundary conditions must be satisfied at some position or positions for all times. Boundary conditions for our problem can be fairly straightforward; we will let the concentrations of the reactants A and