![](bbox=[0.196, 0.183, 0.786, 0.343])

Figure 16.14. A sequence of triangles that can be represented as one triangle strip. Note that the orientation changes from triangle to triangle in the strip, and that the first triangle in the strip sets the orientation of all triangles. Internally, counterclockwise order is kept consistent by traversing vertices [0, 1, 2], [1, 3, 2], [2, 3, 4], [3, 5, 4], and so on.

these triangles are treated as a strip, then a more compact way of sending them to the rendering pipeline is possible. For the first triangle (denoted $T_0$), all three vertices (denoted $v_0$, $v_1$, and $v_2$) are sent, in that order. For subsequent triangles in this strip, only one vertex has to be sent, since the other two have already been sent with the previous triangle. For example, sending triangle $T_1$, only vertex $v_3$ is sent, and the vertices $v_1$ and $v_2$ from triangle $T_0$ are used to form triangle $T_1$. For triangle $T_2$, only vertex $v_4$ is sent, and so on through the rest of the strip.

A sequential triangle strip of $n$ vertices is defined as an ordered vertex list,

$$\{v_0, v_1, \dots, v_{n-1}\},$$ (16.5)

with a structure imposed upon it indicating that triangle $i$ is

$$	riangle v_i v_{i+1} v_{i+2},$$ (16.6)

where $0 \le i < n - 2$. This sort of strip is called sequential because the vertices are sent in the given sequence. The definition implies that a sequential triangle strip of $n$ vertices has $n - 2$ triangles.

The analysis of the average number of vertices for a triangle strip of length $m$ (i.e., consisting of $m$ triangles), also denoted $v_m$, is the same as for triangle fans (see Equation 16.4), since they have the same start-up phase and then send only one vertex per new triangle. Similarly, when $m \to \infty$, $v_m$ for triangle strips naturally also tends toward one vertex per triangle. For $m = 20$, $v_m = 1.1$, which is much better than 3 and is close to the limit of 1.0. As with triangle fans, the start-up cost for the first triangle, always costing three vertices, is amortized over the subsequent triangles.

The attractiveness of triangle strips stems from this fact. Depending on where the bottleneck is located in the rendering pipeline, there is a potential for saving up to