
## Case Studies: Linear Algebraic Equations

The purpose of this chapter is to use the numerical procedures discussed in Chaps. 9, 10, and 11 to solve systems of linear algebraic equations for some engineering case studies. These systematic numerical techniques have practical significance because engineers frequently encounter problems involving systems of equations that are too large to solve by hand. The numerical algorithms in these applications are particularly convenient to implement on personal computers.

Section 12.1 shows how a mass balance can be employed to model a system of reactors. Section 12.2 places special emphasis on the use of the matrix inverse to determine the complex cause-effect interactions between forces in the members of a truss. Section 12.3 is an example of the use of Kirchhoff’s laws to compute the currents and voltages in a resistor circuit. Finally, Sec. 12.4 is an illustration of how linear equations are employed to determine the steady-state configuration of a mass-spring system.

## 12.1 STEADY-STATE ANALYSIS OF A SYSTEM OF REACTORS (CHEMICAL/BIO ENGINEERING)

Background. One of the most important organizing principles in chemical engineering is the conservation of mass (recall Table 1.1). In quantitative terms, the principle is expressed as a mass balance that accounts for all sources and sinks of a material that pass in and out of a volume (Fig. 12.1). Over a finite period of time, this can be expressed as

Accumulation = inputs – outputs

The mass balance represents a bookkeeping exercise for the particular substance being modeled. For the period of the computation, if the inputs are greater than the outputs, the mass of the substance within the volume increases. If the outputs are greater than the inputs, the mass decreases. If inputs are equal to the outputs, accumulation is zero and mass remains constant. For this stable condition, or steady state, Eq. (12.1) can be expressed as

Inputs = outputs

![](img/fc7b42e05f5134f23c6670046af93d32_337_0.png)

### FIGURE 12.1
A schematic representation of mass balance.

Employ the conservation of mass to determine the steady-state concentrations of a system of coupled reactors.

Solution. The mass balance can be used for engineering problem solving by expressing the inputs and outputs in terms of measurable variables and parameters. For example, if we were performing a mass balance for a conservative substance (that is, one that does not increase or decrease due to chemical transformations) in a reactor (Fig. 12.2), we would have to quantify the rate at which mass flows into the reactor through the two inflow pipes and out of the reactor through the outflow pipe. This can be done by taking the product of the flow rate Q (in cubic meters per minute) and the concentration c (in milligrams per cubic meter) for each pipe. For example, for pipe 1 in Fig. 12.2, Q1 = 2 m3/min and c1 = 25 mg/m3; therefore the rate at which mass flows into the reactor through pipe 1 is Q1c1 = (2 m3/min)(25 mg/m3) = 50 mg/min. Thus, 50 mg of chemical flows into the reactor through this pipe each minute. Similarly, for pipe 2 the mass inflow rate can be calculated as Q2c2 = (1.5 m3/min)(10 mg/m3) = 15 mg/min.

Notice that the concentration out of the reactor through pipe 3 is not specified by Fig. 12.2. This is because we already have sufficient information to calculate it on the basis of the conservation of mass. Because the reactor is at steady state, Eq. (12.2) holds and the inputs should be in balance with the outputs, as in

Q1c1 + Q2c2 = Q3c3

Substituting the given values into this equation yields

50 + 15 = 3.5c3

which can be solved for c3 = 18.6 mg/m3. Thus, we have determined the concentration in the third pipe. However, for the computation yields an additional bonus. Because the reactor is well mixed (as represented by the propeller in Fig. 12.2), the concentration will be uniform, or homogeneous, throughout the tank. Therefore the concentration in pipe 3 should be identical to the concentration throughout the reactor. Consequently, the mass balance has allowed us to compute both the concentration in the reactor and in the outflow pipe. Such

### FIGURE 12.2
A steady-state, completely mixed reactor with two inflow pipes and one outflow pipe. The flows Q are in cubic meters per minute, and the concentrations c are in milligrams per cubic meter.

![](img/fc7b42e05f5134f23c6670046af93d32_338_0.png)

![](img/fc7b42e05f5134f23c6670046af93d32_338_1.png)

### FIGURE 12.3
Five reactors linked by pipes.

Because simple algebra was used to determine the concentration for the single reactor in Fig. 12.2, it might not be obvious how computers figure in mass-balance calculations. Figure 12.3 shows a problem setting where computers are not only useful but are a practical necessity. Because there are five interconnected, or coupled, reactors, five simultaneous mass-balance equations are needed to characterize the system. For reactor 1, the rate of mass flow is in

5(10) + Q3(c3

and the rate of mass flow out is

\( Q_{12}c_1 + Q_{15}c_1 \)

Because the system is at steady state, the inflows and outflows must be equal:

\( 5(10) + Q_{31}c_3 = Q_{12}c_1 + Q_{15}c_1 \)

or, substituting the values for flow from Fig. 12.3,

\( 6c_1 - c_3 = 50 \)

Similar equations can be developed for the other reactors:

- \( -3c_1 + 3c_2 = 0 \)
- \( -c_2 + 9c_3 = 160 \)
- \( -c_2 - 8c_3 + 11c_4 - 2c_5 = 0 \)
- \( -3c_1 - c_2 + 4c_5 = 0 \)

A numerical method can be used to solve these five equations for the five unknown concentrations:

\(\{C\}^T = [11.51 \quad 11.51 \quad 19.06 \quad 17.00 \quad 11.51]\)

In addition, the matrix inverse can be computed as

| | | | | |
|---|---|---|---|---|
| 0.16981 | 0.00629 | 0.01887 | 0 | 0 |
| 0.16981 | 0.33962 | 0.01887 | 0 | 0 |
| 0.01887 | 0.03774 | 0.11321 | 0 | 0 |
| 0.06003 | 0.07461 | 0.08748 | 0.09091 | 0.04545 |
| 0.16981 | 0.08962 | 0.01887 | 0 | 0.25000 |

Each of the elements \( a_{ij} \) signifies the change in concentration of reactor \( i \) due to a unit change in loading to reactor \( j \). Thus, the zeros in column 4 indicate that a loading to reactor 4 will have no impact on reactors 1, 2, 3, and 5. This is consistent with the system configuration (Fig. 12.3), which indicates that flow out of reactor 4 does not feed back into any of the other reactors. In contrast, loadings to any of the first three reactors will affect the entire system as indicated by the lack of zeros in the first three columns. Such information is of great utility to engineers who design and manage such systems.

## 12.2 ANALYSIS OF A STATICALLY DETERMINATE TRUSS (CIVIL/ENVIRONMENTAL ENGINEERING)

Background. An important problem in structural engineering is that of finding the forces and reactions associated with a statically determinate truss. Figure 12.4 shows an example of such a truss.

The forces (\( F \)) represent either tension or compression on the members of the truss. External reactions (\( H_2 \), \( V_2 \), and \( V_3 \)) are forces that characterize how the truss intersects with the supporting surface. The hinge at node 2 can transmit both horizontal and vertical forces to the surface, whereas the roller at node 3 transmits only vertical forces. It is observed that the effect of the external loading of 1000 lb is distributed among the various members of the truss.

![](img/fc7b42e05f5134f23c6670046af93d32_340_0.png)

### FIGURE 12.4
Forces on a statically determinate truss.

![](img/fc7b42e05f5134f23c6670046af93d32_340_1.png)

### FIGURE 12.5
Free-body force diagrams for
the nodes of a statically
determinate truss.

Solution. This type of structure can be described as a system of coupled linear algebraic equations. Free-body force diagrams are shown for each node in Fig. 12.5. The sum of the forces in both horizontal and vertical directions must be zero at each node, because the system is at rest. Therefore, for node 1,

\(\Sigma F_H = 0 = -F_1 \cos 30^\circ + F_3 \cos 60^\circ + F_{1,h}\) (12.3)

\(\Sigma F_V = 0 = -F_1 \sin 30^\circ - F_3 \sin 60^\circ + F_{1,v}\) (12.4)

for node 2,

\(\Sigma F_H = 0 = F_2 + F_1 \cos 30^\circ + F_{2,h} + H_2\) (12.5)

\(\Sigma F_V = 0 = F_1 \sin 30^\circ + F_{2,v} + V_2\) (12.6)
