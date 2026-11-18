![](bbox=[0.3, 0.12, 0.6, 0.32])

# FIGURE 5.16 Vertical contributions by Lambert's law. (a) At noon. (b) In the afternoon.

One way to understand this law is to consider a small parallel light source striking a plane, as shown in Figure 5.16. As the source is lowered in the (artificial) sky, the same amount of light is spread over a larger area, and the surface appears dimmer. Returning to the point source of Figure 5.15, we can characterize diffuse reflections mathematically. Lambert's law states that

$R_d \propto \cos \theta,$

where \(\theta\) is the angle between the normal at the point of interest \(\mathbf{n}\) and the direction of the light source \(\mathbf{l}\). If both \(\mathbf{l}\) and \(\mathbf{n}\) are unit-length vectors,<sup>1</sup> then

\(\cos \theta = \mathbf{l} \cdot \mathbf{n}.\)

If we add in a reflection coefficient \(k_d\) representing the fraction of incoming diffuse light that is reflected, we have the diffuse reflection term:

\(I_d = k_d (\mathbf{l} \cdot \mathbf{n}) L_d,\)

If we wish to incorporate a distance term, to account for attenuation as the light travels a distance \(d\) from the source to the surface, we can again use the quadratic attenuation term:

\(I_d = \frac{k_d}{a + bd + cd^2} (\mathbf{l} \cdot \mathbf{n}) L_d.\)