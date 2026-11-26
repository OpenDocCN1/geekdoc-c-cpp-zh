![](bbox=[0.14, 0.1, 0.86, 0.3])

Figure 17.8. Bounded Bézier curve rendering. Left: the curve is shown in canonical texture space. Right: the curve is rendered in screen space. If the condition \(f(u, v) \ge 0\) is used to kill pixels, then the light blue region will result from the rendering.

![](bbox=[0.14, 0.4, 0.86, 0.55])

Figure 17.9. An \(e\) is represented by several straight lines and quadratic Bézier curves (left). In the middle, this representation has been “tessellated” into several bounded Bézier curves (red and blue), and triangles (green). The final result is shown to the right. (Reprinted with permission from Microsoft Corporation.)

curves and cubic curves, and how do to antialiasing using this representation. Because of the importance of text rendering, research in this area has continued. See Section 15.5 for related algorithms.

# 17.1.3 Continuity and Piecewise Bézier Curves

Assume that we have two Bézier curves that are cubic, that is, defined by four control points each. The first curve is defined by \(q_i\), and the second by \(r_i\), \(i = 0, 1, 2, 3\). To join the curves, we could set \(q_3 = r_0\). This point is called a *joint*. However, as shown in Figure 17.10, the joint will not be smooth using this simple technique. The composite curve formed from several curve pieces (in this case two) is called a *piecewise Bézier curve*, and is denoted \(p(t)\) here. Further, assume we want \(p(0) = q_0\), \(p(1) = q_3 = r_0\), and \(p(3) = r_3\). Thus, the times for when we reach \(q_0\), \(q_3 = r_0\), and \(r_3\), are \(t_0 = 0.0\),