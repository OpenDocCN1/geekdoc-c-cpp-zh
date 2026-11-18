![](bbox=[0.31, 0.12, 0.66, 0.27])

![](bbox=[0.31, 0.3, 0.66, 0.43])

FIGURE 7.25 Teapot using texture coordinate generation. (a) In object coordinates. (b) In eye coordinates.

s = a_x x + b_y y + c_z z + d_w w,
t = a_x x + b_y y + c_z z + d_w w.

Figure 7.25(a) shows the teapot with texture coordinate generation in object space. Figure 7.25(b) uses the same equations but with the calculations in eye space. By doing the calculation in object space, the texture is fixed to the object and thus will rotate with the object. Using eye space, the texture pattern changes as we apply transformations to the object and give the illusion of the object moving through a texture field. One of the important applications of this technique is in terrain generation and mapping. We can map surface features as textures directly onto a three-dimensional mesh.

# 7.6.7 Multitexturing

Thus far, we have looked at applying a single texture to an object. However, there are many surface rendering effects that can be implemented by more than a single application of a texture. For example, suppose that we want to apply a shadow to an object whose surface shades are themselves determined by a texture map. We could use a texture map for the shadow, but if there were only a single texture application, this method would not work.