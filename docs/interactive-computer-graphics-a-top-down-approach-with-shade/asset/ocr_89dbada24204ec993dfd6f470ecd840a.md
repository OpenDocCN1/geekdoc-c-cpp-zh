![](bbox=[0.05, 0.12, 0.4, 0.23])

# FIGURE 6.5 Two-dimensional clipping.

projection plane mapped to the viewport on the display. All values are specified as real numbers. We can see that the entire line segment AB appears on the display, whereas none of CD appears. EF and GH have to be shortened before being displayed. Although a line segment is completely determined by its endpoints, GH shows that even if both endpoints lie outside the clipping window, part of the line segment may still appear on the display.

We could compute the intersections of the lines (of which the segments are parts) with the sides of the window and could thus determine the necessary information for clipping. However, we want to avoid intersection calculations, if possible, because each intersection requires a floating-point division. The Cohen-Sutherland algorithm was the first to seek to replace most of the expensive floating-point multiplications and divisions with a combination of floating-point subtractions and bit operations.

The algorithm starts by extending the sides of the window to infinity, thus breaking up space into the nine regions shown in Figure 6.6. Each region can be assigned a unique 4-bit binary number, or **outcode**, $b_0b_1b_2b_3$, as follows. Suppose that $(x, y)$ is a point in the region; then

$$b_0 = \begin{cases} 1 & \text{if } y > y_{\max}, \\ 0 & \text{otherwise.} \end{cases}$$

Likewise, $b_1$ is 1 if $y < y_{\min}$, and $b_2$ and $b_3$ are determined by the relationship between $x$ and the left and right sides of the window. The resulting codes are indicated in Figure 6.7. For each endpoint of a line segment, we first compute the endpoint's outcode, a step that can require eight floating-point subtractions per line segment.

Consider a line segment whose outcodes are given as $o_1 = outcode(x_1, y_1)$ and $o_2 = outcode(x_2, y_2)$. We can now reason on the basis of these outcodes. There are four cases:

+   1. $(o_1 = o_2 = 0)$. Both endpoints are inside the clipping window, as is true for segment $AB$ in Figure 6.7. The entire line segment is inside, and the segment can be sent on to be rasterized.

+   2. $(o_1 \neq 0, o_2 = 0; \text{or vice versa})$. One endpoint is inside the clipping window; one is outside (see segment $CD$ in Figure 6.7). The line segment must be shortened. The nonzero outcode indicates which edge or edges of the window are crossed by the segment. One or two intersections must be computed. Note that after one intersection is computed, we can compute the outcode of the

| 1001 | 1000 | 1010 | y = y_max |
| 0001 | 0000 | 0010 | y = y_min |
| 0101 | 0100 | 0110 | |
| x = x_min | x = x_max | | |

# FIGURE 6.6 Breaking up of space and outcodes.