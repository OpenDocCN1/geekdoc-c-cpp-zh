![](bbox=[0.206, 0.122, 0.775, 0.353])

**FIGURE 6.4** Constrained-based cloth simulation. The left panel depicts a quadratic rag represented by a uniform \( N \times N \)-grid interacting with a solid sphere (covered by the rag). The right panel visualizes the dependencies between the nodes of the rag. The vertical/horizontal edges between neighboring vertices ensure the structural integrity of the rag (solid lines). The diagonal edges enable the rag to resist shearing (dashed lines) and the material (curved lines) between the next but one neighbors provides resistance against shearing of the material (curved lines). See https://www.youtube.com/watch?v=3m9GW_2p9gE for an animation.

+   7. In contrast to common \( n \)-body simulations in physics with \( O(n^2) \) many interaction terms between the \( n \) particles, we want to investigate a constrained-based cloth simulation with only a linear dependency in the number of mass points. For the sake of simplicity, assume a quadratic shape of cloth sampled by \( n = N^2 \) mass points on a uniform grid. The topology of the rag is governed by three distinct constraints which enforce structural integrity and robustness against shearing as well as bending of the material (see Fig. 6.4). The major idea behind the to be parallelized cloth simulation is given by the following workflow:

+   a. Calculate the future positions for each mass point independently using an explicit integration algorithm for ordinary differential equations with constant step size eps. This approach assumes the nodes to be free of any interaction similar to gas particles.

```
```
auto update_positions = [&](T& x, T& y, T& z,
                           T& u, T& v, T& w){
    w = (x*x+y*y+z*z > 1 & z & z > -1) ? w-eps : 0;
    x += eps*u;
    y += eps*v;
    z += eps*w;
};
```
```

+   b. Afterwards, for each combination of nodes (according to the proposed topology) determine the violation of constraints. If a constraint is violated, readjust the positions accordingly by shifting the particles slightly. Note that bias is a small number (e.g. 0.05). Repeat this procedure 8 to 32 times: