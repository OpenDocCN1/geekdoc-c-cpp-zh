apply conversion functions manually. One source of error is using an encoded color instead of its linear form, and another is decoding or encoding a color twice.

The bottom of the two transform expressions is a simple multiply, which arises from a need by digital hardware to make the transform perfectly invertible [1431]. The top expression, involving raising the value to a power, applies to almost the whole range [0.0, 1.0] of input values x. With the offset and scale taken into account, this function closely approximates a simpler formula [49]:

$$ y = f_{\mathrm{display}}^{-1}(x) = x^{1/\gamma}, \tag{5.31} $$

with γ = 2.2. The Greek letter γ is the basis for the name “gamma correction.”

Just as computed values must be encoded for display, images captured by still or video cameras must be converted to linear values before being used in calculations. Any color you see on a monitor or television has some display-encoded RGB triplet that you can obtain from a screen capture or color picker. These values are what are stored in file formats such as PNG, JPEG, and GIF, formats that can be directly sent to a framebuffer for display on the screen without conversion. In other words, whatever you see on the screen is by definition display-encoded data. Before using these colors in shading calculations, we must convert from this encoded form back to linear values. The sRGB transformation we need from display encoding to linear values is

$$ x = f_{\mathrm{sRGB}}(y) = \begin{cases} \left(\frac{y + 0.055}{1.055}\right)^{2.4}, & \text{where } y > 0.04045, \\ \frac{y}{12.92}, & \text{where } y \le 0.04045, \end{cases} \tag{5.32} $$

with y representing a normalized displayed channel value, i.e., what is stored in an image or framebuffer, expressed as a value in the range [0.0,1.0]. This decode function is the inverse of our previous sRGB formula. This means that if a texture is accessed by a shader and output without change, it will appear the same as before being processed, as expected. The decode function is the same as the display transfer function because the values stored in a texture have been encoded to display correctly. Instead of converting to give a linear-response display, we are converting to give linear values.

The simpler gamma display transfer function is the inverse of Equation 5.31:

$$ x = f_{\mathrm{display}}(y) = y^{\gamma}. \tag{5.33} $$

Sometimes you will see a conversion pair that is simpler still, particularly on mobile and browser apps [1666]:

$$ \begin{aligned} y &= f_{\mathrm{simpl}}^{-1}(x) = \sqrt{x}, \\ x &= f_{\mathrm{simpl}}(y) = y^2; \end{aligned} \tag{5.34} $$

that is, take the square root of the linear value for conversion for display, and just multiply the value by itself for the inverse. While a rough approximation, this conversion is better than ignoring the problem altogether.