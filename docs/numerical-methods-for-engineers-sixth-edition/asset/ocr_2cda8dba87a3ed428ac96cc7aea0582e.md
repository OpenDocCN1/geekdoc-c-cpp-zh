| B² - 4AC | Category | Example |
| :--- | :--- | :--- |
| < 0 | Elliptic | Laplace equation (steady state with two spatial dimensions) 
\frac{∂²T}{∂x²} + \frac{∂²T}{∂y²} = 0 |
| = 0 | Parabolic | Heat conduction equation (time variable with one spatial dimension) 
\frac{∂T}{∂t} = k \frac{∂²T}{∂x²} |
| > 0 | Hyperbolic | Wave equation (time variable with one spatial dimension) 
\frac{∂²y}{∂x²} = \frac{1}{c²} \frac{∂²y}{∂t²} |

Eq. (PT8.7) can be classified into one of three categories (Table PT8.1). This classification, which is based on the method of characteristics (for example, see Vichnevetsky, 1981, or Lapidus and Pinder, 1981), is useful because each category relates to specific and distinct engineering problem contexts that demand special solution techniques. It should be noted that for cases where A, B, and C depend on x and y, the equation may actually fall into a different category, depending on the location in the domain for which the equation holds. For simplicity, we will limit the present discussion to PDEs that remain exclusively in one of the categories.

# PT8.1.1 PDEs and Engineering Practice

Each of the categories of partial differential equations in Table PT8.1 conforms to specific kinds of engineering problems. The initial sections of the following chapters will be devoted to deriving each type of equation for a particular engineering problem context. For the time being, we will discuss their general properties and applications and show how they can be employed in different physical contexts.

Elliptic equations are typically used to characterize steady-state systems. As in the Laplace equation in Table PT8.1, this is indicated by the absence of a time derivative. Thus, these equations are typically employed to determine the steady-state distribution of an unknown in two spatial dimensions.

A simple example is the heated plate in Fig. PT8.1a. For this case, the boundaries of the plate are held at different temperatures. Because heat flows from regions of high to low temperature, the boundary conditions set up a potential that leads to heat flow from the hot to the cool boundaries. If sufficient time elapses, such a system will eventually reach the stable or steady-state distribution of temperature depicted in Fig. PT8.1a. The Laplace equation, along with appropriate boundary conditions, provides a means to determine this distribution. By analogy, the same approach can be employed to tackle other problems involving potentials, such as seepage of water under a dam (Fig. PT8.1b) or the distribution of an electric field (Fig. PT8.1c).