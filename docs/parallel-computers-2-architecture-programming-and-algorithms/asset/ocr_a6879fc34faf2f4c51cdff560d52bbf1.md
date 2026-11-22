![](bbox=[0.21, 0.1, 0.78, 0.18])

![](bbox=[0.25, 0.2, 0.63, 0.43])

FIGURE 3.17 Perfect shuffle exchange PSE(11) and perfect shuffle nearest-neighbour PSNN(11) networks; broken lines convert PSE(11) to PSNN(11).

PSSN = {σ(ρ₁), α₁ρ₁, i, x₁(ρₚ), σ(p)}.

Both of these switches can be generalised to more than one dimension, as for the nearest-neighbour switch. However in the limiting case k = p, both are equivalent to the binary hypercube.

# 3.3.5 Some properties of single-stage networks

Single-stage networks or switches can be used iteratively to simulate a connection network. By iteration we mean that after one pass through the switch, the output at a given processor will be passed on as input to the same or another switch setting. Thus, for a given network, it is important to know how many iterations will be required to establish a mapping. This may affect the speed of the computation, especially if a large number of iterations are required.

To compare the networks discussed above, we introduce the concept of distance through the network. For example, the distance between two nodes i and j in the network is defined as the number of iterations required to establish the mapping i → j. Having defined this we introduce two distance measures, which are a function of a given network and which give an indication of the effectiveness of the network. These measures were first