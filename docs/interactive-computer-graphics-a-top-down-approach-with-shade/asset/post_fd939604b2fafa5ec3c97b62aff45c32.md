
![](img/35e619ad054ed9864569136343c33f02_97_0.png)

FIGURE 2.22 Attributes for (a) lines and (b) polygons.

Attributes may be associated with, or bound to, geometric objects, such as the color of a cube. Often we will find it better to model an object such as the cube by its individual faces and to specify attributes for the faces. Hence, a cube would be green because its six faces are green. Each face could then be described by two triangles so ultimately a green cube would be rendered as 12 green triangles.

If we go one step further, we see that each of the triangles is specified through three vertices. In a pipeline architecture, each vertex is processed independently through a vertex shader. Hence, we can associate properties with each vertex. For example, if we assign a different color to each vertex of a polygon, the rasterizer can interpolate these vertex colors to obtain different colors for each fragment. These vertex attributes may also be dependent on the application. For example, in a simulation of heat distribution of some object, the application might determine a temperature for each vertex defining the object. In Chapter 3, we will include vertex attribute data in the array with our vertex locations that is sent to the GPU.

In systems that use immediate-mode graphics and a pipeline architecture, some attributes are part of the state of the graphics systems. Hence, there would be a current color that would be used to render all primitives until changed by some state-changing function such as

```
set_current_color(color);
```

Likewise, there would be attribute-setting functions for a variety of attributes.⁵

Each geometric type has a set of attributes. For example, a point has a color attribute and a size attribute. Line segments can have color, thickness, and pattern (solid, dashed, or dotted). Filled primitives, such as polygons, have more attributes because we must use multiple parameters to specify how the fill should be done. We can fill with a solid color or a pattern. We can decide not to fill the polygon and to display only its edges. If we fill the polygon, we might also display the edges in a color different from that of the interior.

5. Earlier versions of OpenGL contained state-setting functions such as glColor, glLineWidth, and glStipple. These deprecated attributes can be implemented in your shaders.

![](img/35e619ad054ed9864569136343c33f02_98_0.png)

FIGURE 2.23 Stroke-text attributes.

In systems that support stroke text as a primitive, there is a variety of attributes. Some of these attributes are demonstrated in Figure 2.23; they include the direction of the text string, the path followed by successive characters in the string, the height and width of the characters, the font, and the style (bold, italic, underlined).

Although the notion of current state works well for interactive applications, it is inconsistent with our physical intuition. A box is green or red. It either contains a pattern on its surfaces or it doesn’t. Object-oriented graphics takes a fundamentally different approach in which attributes are part of a geometric object. In Chapter 8, we will discuss scene graphs, which are fundamental to systems such as Open Scene Graph, and we will see that they provide another higher-level object-oriented approach to computer graphics.

## 2.5 COLOR

Color is one of the most interesting aspects of both human perception and computer graphics. We can use the model of the human visual system from Chapter 1 to obtain a simple but useful color model. Full exploitation of the capabilities of the human visual system using computer graphics requires a far deeper understanding of the human anatomy, physiology, and psychophysics. We will present a more sophisticated development in Chapter 6.

![](img/35e619ad054ed9864569136343c33f02_98_1.png)

A visible color can be characterized by a function C(λ) that occupies wavelengths from about 350 to 780 nm, as shown in Figure 2.24. The value for a given wavelength λ in the visible spectrum gives the intensity of that wavelength in the color.

Although this characterization is accurate in terms of a physical color whose properties we can measure, it does not take into account how we perceive color. As noted in Chapter 1, the human visual system has three types of cones responsible for

FIGURE 2.24 A color distribution.

![](img/35e619ad054ed9864569136343c33f02_99_0.png)

FIGURE 2.25 Color formation. (a) Additive color. (b) Subtractive color.

color vision. Hence, our brains do not receive the entire distribution C(λ) for a given color but rather three values—the tristimulus values—are the responses of the three types of cones to the color. This reduction of a color to three values leads to the basic tenet of three-color theory: if two colors produce the same tristimulus values, then they are visually indistinguishable.

A consequence of this tenet is that, in principle, a display needs only three primary colors to produce the three tristimulus values needed for a human observer. We vary the intensity of each primary to produce a color, as we saw for the CRT in Chapter 1. The CRT is one example of the use of additive color, where the primary colors add together to give the perceived color. Other examples that use additive color include projectors and slide (positive) film. In such systems, the primaries are usually red, green, and blue. With additive color, primaries add light to an initially black display, yielding the desired color.

For processes such as commercial printing and painting, a subtractive color model is more appropriate. Here we start with a white surface, such as a sheet of paper. Colored pigments remove color components from light that is striking the surface. If we assume that white light hits the surface, a particular point will be red if all components of the incoming light are absorbed by the surface except for wavelengths in the red part of the spectrum, which is reflected. In subtractive systems, the primaries are usually the complementary colors: cyan, magenta, and yellow (CMY; Figure 2.25). We will not explore subtractive color here. You need to know only that an RGB additive system has a dual a CMY subtractive system (see Exercise 2.8).

We can view a color as a point in a color solid, as shown in Figure 2.26 and in Color Plate 21. We draw the solid using a coordinate system corresponding to the three primaries. The distance along a coordinate axis represents the amount of corresponding primary in the color. If we normalize the maximum value of each primary to be 1, then we can represent any color that we can produce with this set of primaries as a point in a unit cube. The vertices of the cube correspond to black (no primaries on); red, green, and blue (one primary fully on); the pairs of primaries, cyan (green and blue fully on), magenta (red and blue fully on), and yellow (red and green fully on); and white (all primaries fully on). The principal diagonal of

![](img/35e619ad054ed9864569136343c33f02_100_0.png)

FIGURE 2.26 Color solid.

the cube connects the origin (black) with white. All colors along this line have equal tristimulus values and appear as shades of gray.

There are many matters that we are not exploring fully here and will return to in Chapter 6. Most concern the differences among various sets of primaries or the limitations conferred by the physical constraints of real devices. In particular, the set of colors produced by one device—its *color gamut*—is not the same as for other devices, nor will it match the human's color gamut. In addition, the tristimulus values used on one device will not produce the same visible color as the same tristimulus values used on another device.

### 2.5.1 RGB Color

Now we can look at how color is handled in a graphics system from the programmer's perspective—that is, through the API. There are two different approaches. We will stress the **RGB-color model** because an understanding of it will be crucial for our later discussion of shading. Historically, the **indexed-color model** (Section 2.5.2) was easier to support in hardware because of its lower memory requirements and the limited colors available on displays, but in modern systems RGB color has become the norm.

In a three-primary-color, additive-color RGB system, there are conceptually separate buffers for red, green, and blue images. Each pixel has separate red, green, and blue components that correspond to locations in memory (Figure 2.27). In a typical system, there might be a 1280 x 1024 array of pixels, and each pixel might consist of 24 bits (3 bytes): 1 byte for each of red, green, and blue. With present commodity graphics cards having up to 12GB of memory, there is no longer a problem of storing and displaying the contents of the frame buffer at video rates.

As programmers, we would like to be able to specify any color that can be stored in the frame buffer. For our 24-bit example, there are 2^24 possible colors, sometimes referred to as 16M colors, where M denotes 1024^2. Other systems may
