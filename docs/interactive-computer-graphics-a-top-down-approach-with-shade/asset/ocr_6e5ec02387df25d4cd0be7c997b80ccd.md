The term \( f_{ij} \) is called the **form factor** between patch \( i \) and patch \( j \). It represents the fraction of the energy leaving patch \( i \) that reaches patch \( j \). The form factor depends on how the two patches are oriented relative to each other, how far they are from each other, and whether any other patches occlude the light from patch \( j \) and prevent it from reaching patch \( i \). We will discuss the calculation of these factors in the next subsection. The reflectivity of patch \( i \) is \( \rho_i \).

There is a simple relationship between the factors \( f_{ij} \) and \( f_{ji} \) known as the **reciprocity equation**.

\( f_{ij}a_i = f_{ji}a_j \).

Substituting into the equation for the equation for the patch intensities, we find

\( b_i a_i = \epsilon_i a_i + \rho_i \sum_{j=0}^n f_{ij} b_j a_j \).

We can now divide by \( a_i \), obtaining an equation for the patch radiocity:

\( b_i = \epsilon_i + \rho_i \sum_{j=0}^n f_{ij} b_j \).

This result is called the **radiocity equation**.

Assuming that we have computed the form factors, we have a set of \( n \) linear equations in the \( n \) unknown radiosities. Comparing this equation to the rendering equation, we can see that if the patches were made smaller and smaller, in the limit we would have an infinite number of patches. The sum would become an integral, and the resulting radiosity equation would be a special case of the rendering equation in which all surfaces are perfectly diffuse reflectors.

We can put these equations in matrix form by defining the column matrix of radiocities

\(\mathbf{b} = [b_i],\)

a column matrix of the patch emissions

\(\mathbf{e} = [e_i],\)

a diagonal matrix from the reflection coefficients

\(\mathbf{R} = [\tau_{ij}], \quad a_{ij} = \begin{cases} \rho_i & \text{if } i=j, \\ 0 & \text{otherwise,} \end{cases}\)

and a matrix of the form factors

\(\mathbf{F} = [f_{ij}].\)