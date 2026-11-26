

## 5.2. 光源

and intensity; indirect lighting adds even more variation. As we will see in Chapter 9, physically based, photorealistic shading models need to take all these parameters into account.

和强度；间接光照增加了更多的变化。如我们在第9章中将看到的，基于物理的、照片级逼真的着色模型需要考虑所有这些参数。

In contrast, stylized shading models may use lighting in many different ways, depending on the needs of the application and visual style. Some highly stylized models may have no concept of lighting at all, or (like our Gooch shading example) may only use it to provide some simple directionality.

相比之下，风格化着色模型可能以多种不同的方式使用光照，具体取决于应用程序的需求和视觉风格。某些高度风格化的模型可能根本没有光照的概念，或者（如我们的Gooch着色示例）可能仅使用它来提供一些简单的方向性。

The next step in lighting complexity is for the shading model to react to the presence or absence of light in a binary way. A surface shaded with such a model would have one appearance when lit and a different appearance when unaffected by light. This implies some criteria for distinguishing the two cases: distance from light sources, shadowing (which will be discussed in Chapter 7), whether the surface is facing away from the light source (i.e., the angle between the surface normal **n** and the light vector **l** is greater than 90°, or some combination of these factors).

光照复杂性的下一步是着色模型以二进制方式对光的存在或不存在做出反应。使用此类模型着色的表面在受光时会有一种外观，在不受光影响时会有另一种外观。这意味着区分这两种情况的一些标准：距离光源的距离、阴影（将在第7章中讨论）、表面是否背向光源（即，表面法线 **n** 与光向量 **l** 之间的角度大于90°，或这些因素的某些组合）。

It is a small step from the binary presence or absence of light to a continuous scale of light intensities. This could be expressed as a simple interpolation between absence and full presence, which implies a bounded range for the intensity, perhaps 0 to 1, or as an unbounded quantity that affects the shading in some other way. A common option for the latter is to factor the shading model into lit and unlit parts, with the light intensity k_light linearly scaling the lit part:

从光的二进制存在或不存在到光强度的连续尺度，这只是一小步。这可以表示为不存在和完全存在之间的简单插值，这意味着强度有一个有界范围，也许是0到1，或者作为一种以其他方式影响着色的无界量。后者的一个常见选项是将着色模型分解为受光部分和未受光部分，其中光强度 k_light 线性地缩放受光部分：

c_shaded = f_unlit(n, v) + k_light f_lit(l, n, v). (5.3)

This easily extends to an RGB light color c_light,

这可以轻松扩展到RGB光颜色 c_light，

c_shaded = f_unlit(n, v) + c_light f_lit(l, n, v). (5.4)

and to multiple light sources,

以及到多个光源，

c_shaded = f_unlit(n, v) + sum_{i=1}^n c_light,i f_lit(l_i, n, v). (5.5)

The unlit part f_unlit(n, v) corresponds to the “appearance when unaffected by light” of shading models that treat light as a binary. It can have various forms, depending on the desired visual style and the needs of the application. For example, f_unlit() = (0, 0, 0) would cause any surface unaffected by a light source to be colored pure black. Alternately, the unlit part could express some form of stylized appearance for unlit objects, similar to the Gooch model’s cool color for surfaces facing away from light. Often, this part of the shading model expresses some form of lighting that does not come directly from explicitly placed light sources, such as light from the sky or light bounced from surrounding objects. These other forms of lighting will be discussed in Chapters 10 and 11.

未受光部分 f_unlit(n, v) 对应于将光视为二进制的着色模型中“不受光影响时的外观”。它可以有各种形式，具体取决于所需的视觉风格和应用程序的需求。例如，f_unlit() = (0, 0, 0) 会导致任何不受光源影响的表面被着色为纯黑色。或者，未受光部分可以表达未受光物体的某种风格化外观，类似于Gooch模型中背向光表面的冷色。通常，着色模型的这一部分表达了一种不直接来自显式放置光源的光照形式，例如来自天空的光或从周围物体反射的光。这些其他形式的光照将在第10章和第11章中讨论。

We mentioned earlier that a light source does not affect a surface point if the light direction l is more than 90° from the surface normal n, in effect coming from underneath the surface. This can be thought of as a special case of a more general relationship between the light's direction, relative to the surface, and its effect on shading. Although physically based, this relationship can be derived from simple geometrical principles and is useful for many types of non-physically based, stylized shading models as well.

我们之前提到过，如果光方向 l 与表面法线 n 相差超过90°，即实际上是从表面下方射来，则光源不会影响表面点。这可以被视为光方向（相对于表面）及其对着色影响之间更一般关系的一个特例。尽管基于物理，但这一关系可以从简单的几何原理推导出来，并且对许多类型的非基于物理的、风格化着色模型也很有用。

The effect of light on a surface can be visualized as a set of rays, with the density of rays hitting the surface corresponding to the light intensity for surface shading purposes. See Figure 5.4, which shows a cross section of a lit surface. The spacing between light rays hitting the surface along that cross section is inversely proportional to the cosine of the angle between **l** and **n**. So, the overall density of light rays hitting the surface is proportional to the cosine of the angle between **l** and **n**, which, as we have seen earlier, is equal to the dot product between those two unit-length vectors. Here we see why it is convenient to define the light vector **l** opposite to the light's direction of travel; otherwise we would have to negate it before performing the dot product.

光对表面的影响可以可视化为一组光线，射中表面的光线密度对应于表面着色用的光强度。参见图5.4，它显示了受光表面的横截面。沿该横截面射中表面的光线之间的间距与 **l** 和 **n** 之间角度的余弦成反比。因此，射中表面的光线总密度与 **l** 和 **n** 之间角度的余弦成正比，如前面所见，这等于这两个单位长度向量的点积。在这里我们可以看出，为什么将光向量 **l** 定义为与光的传播方向相反很方便；否则，我们在执行点积之前需要先对其取反。

More precisely, the ray density (and thus the light's contribution to shading) is proportional to the dot product when it is positive. Negative values correspond to light rays coming from behind the surface, which have no effect. So, before multiplying the light's shading by the lighting dot product, we need to first clamp the dot product to 0. Using the x+ notation introduced in Section 1.2, which means clamping negative values to zero, we have

更准确地说，光线密度（因此光对着色的贡献）与点积成正比，当点积为正时。负值对应于来自表面背面的光线，这些光线没有影响。因此，在将光的着色乘以光照点积之前，我们需要先将点积限制到0。使用第1.2节中引入的 x+ 表示法，它意味着将负值限制为零，我们有

c_shaded = f_unlit(n, v) + \sum_{i=1}^n (l_i \cdot n)^+ c_light f_lit(l_i, n, v). (5.6)

Shading models that support multiple light sources will typically use one of the structures from Equation 5.5, which is more general, or Equation 5.6, which is required for physically based models. It can be advantageous for stylized models as well, since it helps ensure an overall consistency to the lighting, especially for surfaces that are facing away from the light or are shadowed. However, some models are not a good fit for that structure; such models would use the structure in Equation 5.5.

支持多个光源的着色模型通常会使用方程5.5（更通用）或方程5.6（基于物理模型所需）中的一种结构。这对风格化模型也可能有利，因为它有助于确保光照的整体一致性，特别是对于背向光源或处于阴影中的表面。然而，有些模型不适合该结构；此类模型将使用方程5.5中的结构。

The simplest possible choice for the function f_lit() is to make it a constant color,

f_lit() 最简单的可能选择是将其设为常量颜色，

f_lit() = c_surface. (5.7)

which results in the following shading model:

这会产生以下着色模型：

c_shaded = f_unlit(n, v) + \sum_{i=1}^n (l_i \cdot n)^+ c_light c_surface. (5.8)

The lit part of this model corresponds to the Lambertian shading model, after Johann Heinrich Lambert [967], who published it in 1760! This model works in the context of ideal diffusely reflecting surfaces, i.e., surfaces that are perfectly matte. We present here a somewhat simplified explanation of Lambert's model, which will be covered with more rigor in Chapter 9. The Lambertian model can be used by itself for simple shading, and it is a key building block in many shading models.

该模型的受光部分对应于兰伯特着色模型，以约翰·海因里希·兰伯特 [967]命名，他于1760年发表了该模型！该模型适用于理想漫反射表面的上下文，即完全哑光的表面。我们在此对兰伯特模型做了一个有些简化的解释，该模型将在第9章中以更严谨的方式介绍。兰伯特模型可以单独用于简单着色，并且是许多着色模型中的关键构建块。

We can see from Equations 5.3-5.6 that a light source interacts with the shading model via two parameters: the vector l pointing toward the light and the light color c_light. There are various different types of light sources, which differ primarily in how these two parameters vary over the scene.

从方程5.3-5.6可以看出，光源通过两个参数与着色模型交互：指向光源的向量 l 和光颜色 c_light。有各种不同类型的光源，它们主要区别在于这两个参数在场景中如何变化。

We will next discuss several popular types of light sources, which have one thing in common: At a given surface location, each light source illuminates the surface from only one direction l. In other words, the light source, as seen from the shaded surface location, is an infinitesimally small point. This is not strictly true for real-world lights, but most light sources are small relative to their distance from illuminated surfaces, making this a reasonable approximation. In Sections 7.1.2 and 10.1, we will discuss light sources that illuminate a surface location from a range of directions, i.e., “area lights.”

接下来我们将讨论几种流行的光源类型，它们有一个共同点：在给定的表面位置，每个光源仅从一个方向 l 照亮表面。换句话说，从着色表面位置来看，光源是一个无限小的点。对于现实世界中的灯光，这并不完全正确，但大多数光源相对于其到受光表面的距离来说都很小，因此这是一个合理的近似。在第7.1.2节和第10.1节中，我们将讨论从一系列方向照亮表面位置的光源，即“区域光”。

### 5.2.1 Directional Lights

### 5.2.1 方向光

Directional light is the simplest model of a light source. Both l and c_light are constant over the scene, except that c_light may be attenuated by shadowing. Directional lights have no location. Of course, actual light sources do have specific locations in space. Directional lights are abstractions, which work well when the distance to the light is large relative to the scene size. For example, a floodlight 20 feet away illuminating a small tabletop diorama could be represented as a directional light. Another example is pretty much any scene lit by the sun, unless the scene in question is something such as the inner planets of the solar system.

方向光是光源的最简单模型。l 和 c_light 在场景中都是常量，只是 c_light 可能会因阴影而衰减。方向光没有位置。当然，实际光源在空间中确实有特定位置。方向光是抽象概念，当光源距离相对于场景大小来说很大时，它们效果很好。例如，距离20英尺远的泛光灯照亮一个小型桌面微缩景观，可以表示为方向光。另一个例子是几乎任何由太阳照亮的场景，除非所讨论的场景是诸如太阳系内行星之类的东西。

The concept of a directional light can be somewhat extended to allow varying the value of c_light while the light direction l remains constant. This is most often done to bound the effect of the light to a particular part of the scene for performance or creative reasons. For example, a region could be defined with two nested (one inside the other) box-shaped volumes, where c_light is equal to (0,0,0) (pure black) outside the outer box, is equal to some constant value inside the inner box, and smoothly interpolates between those extremes in the region between the two boxes.

方向光的概念可以在某种程度上扩展，以允许在光方向 l 保持不变的同时改变 c_light 的值。这通常是为了出于性能或创意原因，将光的效果限制在场景的特定部分。例如，可以定义一个由两个嵌套（一个在另一个内部）的盒状体积组成的区域，在外盒之外 c_light 等于 (0,0,0)（纯黑色），在内盒内等于某个常量值，并在两个盒子之间的区域内在这两个极端之间平滑插值。

### 5.2.2 Punctual Lights

### 5.2.2 点状光源

A punctual light is not one that is on time for its appointments, but rather a light that has a location, unlike directional lights. Such lights also have no dimensions to them, no shape or size, unlike real-world light sources. We use the term “punctual,” from the Latin punctus meaning “point,” for the class consisting of all sources of illumination that originate from a single, local position. We use the term “point light” to mean a specific kind of emitter, one that shines light equally in all directions. So, point and spotlight are two different forms of punctual lights. The light direction vector l varies depending on the location of the currently shaded surface point p_0 relative to the punctual light’s position p_light:

点状光源并不是指准时赴约的灯，而是指具有位置的光源，不同于方向光。此类光源也没有尺寸、形状或大小，不同于现实世界中的光源。我们使用术语“点状光源”（punctual，源自拉丁语punctus，意为“点”）来指代所有源自单一局部位置的照明源类别。我们使用术语“点光源”（point light）来指代一种特定的发射器，即向所有方向均匀发光的发射器。因此，点光源和聚光灯是两种不同形式的点状光源。光方向向量 l 因当前着色表面点 p_0 相对于点状光源位置 p_light 的位置而异：

```
l = (p_light - p_0) / ||p_light - p_0||.
(5.9)
```

This equation is an example of vector normalization: dividing a vector by its length to produce a unit-length vector pointing in the same direction. This is another common shading operation, and, like the shading operations we have seen in the previous section, it is a built-in function in most shading languages. However, sometimes an intermediate result from this operation is needed, which requires performing the normalization explicitly, in multiple steps, using more basic operations. Applying this to the punctual light direction computation gives us the following:

这个方程是向量归一化的一个示例：将向量除以其长度，以产生指向相同方向的单位长度向量。这是另一种常见的着色操作，就像我们在上一节中看到的着色操作一样，它是大多数着色语言中的内置函数。但是，有时需要此操作的中间结果，这需要使用更基本的操作，以多个步骤显式执行归一化。将此应用于点状光源方向计算，我们得到以下内容：

```
d = p_light - p_0,
r = sqrt(d · d),
l = d / r.
(5.10)
```

Since the dot product of two vectors is equal to the product of the two vector’s lengths with the cosine of the angle between them, and the cosine of 0° is 1.0, the dot product

由于两个向量的点积等于两个向量长度的乘积乘以它们之间角度的余弦，而0°的余弦为1.0，因此点积

