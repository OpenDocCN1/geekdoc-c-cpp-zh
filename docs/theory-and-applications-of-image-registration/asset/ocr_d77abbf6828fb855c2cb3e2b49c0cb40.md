# ### 2.2.1 Calculating Geometric Gradients

The tangent direction θ at a curve point with parameter u is defined by

$$\theta(u)=\arctan\left(\frac{dy(u)}{dx(u)}\right) \tag{2.10}$$

or

$$\theta(u)=\arctan\left(\frac{dy(u)/du}{dx(u)/du}\right). \tag{2.11}$$

Since

$$\frac{dx(u)}{du}=\left.\frac{x(u+\delta u)-x(u)}{\delta u}\right|_{\delta u\to 0}, \tag{2.12}$$

to estimate dx(u)/du, x(u) is computed at two very close values of u and their difference is divided by the difference in their u values. That is,

$$\frac{dx(u)}{du}=\frac{x(u+\delta u)-x(u-\delta u)}{2\delta u}. \tag{2.13}$$

Similarly,

$$\frac{dy(u)}{du}=\frac{y(u+\delta u)-y(u-\delta u)}{2\delta u}. \tag{2.14}$$

δu is a very small increment, such as 0.01. With such a small increment in u, the difference between the actual and estimated tangent directions will be negligible considering that θ will be quantized to create the histogram of tangent directions. All tangent directions are changed between 0 and π so that independent of the direction a contour is traced, the same tangent direction is obtained at a point. The tangent direction θ(u) at point **p**(u) on the curve approximating contour **P** is considered the geometric gradient direction at pixel **p** on the contour.

By computing geometric gradient directions along the RaG curve that approximates the circular edge contour in Fig. 2.3a at uniform increments du = 0.01 and creating the histogram of the geometric gradient directions, the histogram depicted in red in Fig. 2.4 is obtained. The histogram is almost flat, showing no significant preferred orientation. Due to large linear segments along the contour with angles that are a multiple of 45°, small bumps are observed at those angles. The bumps will get smaller by increasing the smoothness parameter σ in curve fitting. The histogram of geometric gradient directions for the curve that approximates the elliptic edge contour in Fig. 2.3b is depicted in blue in Fig. 2.4. The peak orientation at 30° is obvious.

To determine the curvature value at a curve point, first, d²x(u)/du² and d²y(u)/du² are estimated from changes in dx(u) and dy(u) over a small change