results almost instantaneously, the Evolutionary method is exhaustive and requires around 30 seconds to reach the result. In any case, the example illustrates its advantage when more than one local extremum is present. The following example shows how physical constraints are incorporated in a Solver scenario.

# Example 5.2 Optimizing the Design of a Grain Storage Bin

Figure 5.25 depicts a grain storage bin with a cylindrical upper section and a conical base. The formulas associated with the bin volume and surface area, neglecting the top, are included in the figure. The problem to be solved is to determine, for a bin of given total volume, what are the dimensions that minimize the material (surface area) required to build the bin. In formulating the problem, there are constraints that must be incorporated:

+   - The total volume of the bin is specified
+   - The conical angle must be less than the angle of repose of the grain

The first of these is an equality constraint, and the second is an inequality constraint. The reason for the second is to keep the conical wall steep enough that the grain will flow out of the bin without “hanging up” or bridging (particles binding together to form an arch above the outlet).

We consider an example with the following specifications where the grain considered is dry corn:

$V = V_{cyl} + V_{con} = 10 \text{ m}^3$

\(\phi_{max} = 20.4^\circ\)

To solve this optimization problem, we create a spreadsheet with example values of $t$, $h_{cyl}$ and $h_{con}$. This is shown in Figure 5.26. The formulas are shown in the figure, and the initial values for radius and the two heights do not meet the constraints.

![](bbox=[0.25, 0.68, 0.75, 0.88])

FIGURE 5.25 Grain bin with dimensions and formulas.