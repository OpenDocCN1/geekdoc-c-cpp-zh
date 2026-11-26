![](bbox=[0.26, 0.18, 0.74, 0.35])

Figure 17.51. The masks for an ordinary vertex in Loop's subdivision scheme. Note that after using these masks, the resulting sum should be divided as shown. (Illustration after Lee et al. [1006].)

order derivatives are particularly simple. Their masks are shown in Figure 17.51. For an extraordinary vertex (valence \(n \neq 6\)), the third term in rows one and two in Equation 17.69 is omitted. (An example using displacement mapping with Loop subdivision is shown in Figure 17.52.)

When a displaced surface is far away from the viewer, standard bump mapping could be used to give the illusion of this displacement. Doing so on geometry processing. Some bump mapping schemes need a tangent-space coordinate system at the vertex, and the following can be used for that: \((\mathbf{b}, \mathbf{t}, \mathbf{n})\), where \(\mathbf{t} = \mathbf{p}_u / ||\mathbf{p}_u||\) and \(\mathbf{b} = \mathbf{n} \times \mathbf{t}\).

Nielner and Loop [1281] present a similar method as the one presented above by Lee et al., but they use Catmull-Clark surfaces and use direct evaluation of the derivatives on the displacement function, which is faster. They also use the hardware tessellation pipeline (Section 3.6) for rapid tessellation.

![](bbox=[0.18, 0.64, 0.8, 0.79])

Figure 17.52. To the left is a coarse mesh. In the middle, it is subdivided using Loop's subdivision scheme. The right image shows the displaced subdivision surface. (Image courtesy of Aaron Lee, Henry Moreton, and Hugues Hoppe.)