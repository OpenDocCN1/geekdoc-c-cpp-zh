![](bbox=[0.03, 0.05, 0.24, 0.2])

FIGURE 29.7 A boundary node (0, j) on the left edge of a heated plate. To approximate the derivative normal to the edge (that is, the x derivative), an imaginary point (-1, j) is located a distance Δx beyond the edge.

derivative is given. This is commonly referred to as a Neumann boundary condition. For the heated-plate problem, this amounts to specifying the heat flux rather than the temperature at the boundary. One example is the situation where the edge is insulated. In this case, the derivative is zero. This conclusion is drawn directly from Eq. (29.4) because insulating a boundary means that the heat flux (and consequently the gradient) must be zero. Another example would be where heat is lost across the edge by predictive mechanisms such as radiation or convection.

Figure 29.7 depicts a node (0, j) at the left edge of a heated plate. Applying Eq. (29.8) at the point gives

T_{1,j} + T_{-1,j} + T_{0,j+1} + T_{0,j-1} - 4T_{0,j} = 0

Notice that an imaginary point (-1, j) lying outside the plate is required for this equation. Although this exterior fictitious point might seem to represent a problem, it actually serves as the vehicle for incorporating the derivative boundary condition into the problem. This is done by representing the first derivative in the x dimension at (0, j) by the finite divided difference

\frac{\partial T}{\partial x} \approx \frac{T_{i,j} - T_{i-1,j}}{2 \Delta x}

which can be solved for

T_{-1,j} = T_{1,j} - 2 \Delta x \frac{\partial T}{\partial x}

Now we have a relationship for T_{-1,j} that actually includes the derivative. It can be substituted into Eq. (29.19) to give

2T_{1,j} - 2 \Delta x \frac{\partial T}{\partial x} + T_{0,j+1} + T_{0,j-1} - 4T_{0,j} = 0

Thus, we have incorporated the derivative into the balance.

Similar relationships can be developed for derivative boundary conditions at the other edges. The following example shows how this is done for the heated plate.

# EXAMPLE 29.3 Heated Plate with an Insulated Edge

Problem Statement. Repeat the same problem as in Example 29.1, but with the lower edge insulated.

Solution. The general equation to characterize a derivative at the lower edge (that is, at j = 0) of a heated plate is

T_{i+1,0} + T_{i-1,0} + 2T_{i,1} - 2 \Delta y \frac{\partial T}{\partial y} - 4T_{i,0} = 0

For an insulated edge, the derivative is zero and the equation becomes

T_{i+1,0} + T_{i-1,0} + 2T_{i,1} - 4T_{i,0} = 0