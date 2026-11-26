

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_171_0.png)

图 5.32. 一块红色薄纱布料和一个红色塑料滤光片，产生不同的透明度效果。请注意阴影也有所不同。（照片由 Morgan McGuire 提供。）

薄纱布料的现实效果。织物后方物体的视图被部分遮挡——织物的纱线是不透明的。在实践中，松散织物的 alpha 覆盖率随角度变化 [386]。我们在这里要说明的是，alpha 模拟了材料覆盖像素的程度。

The **over** operator is less convincing simulating other transparent effects, most notably viewing through colored glass or plastic. A red filter held in front of a blue object in the real world usually makes the blue object look dark, as this object reflects little light that can pass through the red filter. See Figure 5.32. When **over** is used for blending, the result is a portion of the red and the blue added together. It would be better to multiply the two colors together, as well as adding in any reflection off the transparent object itself. This type of physical transmittance is discussed in Sections 14.5.1 and 14.5.2.

Of the basic blend stage operators, **over** is the one commonly used for a transparency effect [199, 1429]. Another operation that sees some use is *加法混合*, where pixel values are simply summed. That is,

```
$c_o = \alpha_s c_s + c_d$ (5.25)
```

This blending mode can work well for glowing effects such as lightning or sparks that do not attenuate the pixels behind but instead only brighten them [1813]. However, this mode does not look correct for transparency, as the opaque surfaces do not appear

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_172_0.png)

图 5.33. 左侧使用 z-缓冲区渲染透明度的模型。以任意顺序渲染网格会产生严重错误。右侧，深度剥离以额外通道为代价提供了正确的外观。（图片由 NVIDIA 公司提供。）

filtered [1192]. For several layered semitransparent surfaces, such as smoke or fire, additive blending has the effect of saturating the colors of the phenomenon [1273].

To render transparent objects properly, we need to draw them after the opaque objects. This is done by rendering all opaque objects first with blending off, then rendering the transparent objects with over turned on. In theory we could always have over on, since an opaque alpha of 1.0 would give the source color and hide the destination color, but doing so is more expensive, for no real gain.

A limitation of the z-buffer is that only one object is stored per pixel. If several transparent objects overlap the same pixel, the z-buffer alone cannot hold and later reveal the effect of all the visible objects. When using over the transparent surfaces at any given pixel generally need to be rendered in back-to-front order. Not doing so can give incorrect perceptual cues. One way to achieve this ordering is not to sort individual objects by, say, the distance of their centroids along the view direction. This rough sorting can work reasonably well, but has a number of problems under various circumstances. First, the order is just an approximation, so objects classified as more distant may be in front of objects considered nearer. Objects that interpenetrate are impossible to resolve on a per-mesh basis for all view angles, short of breaking each mesh into separate pieces. See the left image in Figure 5.33 for an example. Even a single mesh with concavities can exhibit sorting problems for view directions where it overlaps itself on the screen.

Nonetheless, because of its simplicity and speed, as well as needing no additional memory or special GPU support, performing a rough sort for transparency is still commonly used. If implemented, it is usually best to turn off z-depth replacement when performing transparency. That is, the z-buffer is still tested normally, but surviving surfaces do not change the z-depth stored; the closest opaque surface's depth is left intact. In this way, all transparent objects will at least appear in some form, versus suddenly appearing or disappearing when a camera rotation changes the sort order. Other techniques can also help improve the appearance, such as drawing each transparent mesh twice as you go, first rendering backfaces and then frontfaces [1192, 1255].

The over equation can also be modified so that blending front to back gives the same result. This blending mode is called the under operator:

```
c_o = \alpha_s c_d + (1 - \alpha_d) c_s, \quad [\text{under operator}],
a_o = \alpha_s(1 - \alpha_d) + \alpha_d = \alpha_s - \alpha_s \alpha_d + \alpha_d. \quad (5.26)
```

Note that under requires the destination to maintain an alpha value, which over does not. In other words, the destination—the closer transparent surface being blended under—is not opaque and so needs to have an alpha value. The under formulation is like over, but with source and destination swapped. Also, notice that the formula for computing alpha is order-independent, in that the source and destination alphas can be swapped, with the same final alpha being the result.

The equation for alpha comes from considering the fragment's alphas as coverages. Porter and Duff [1429] note that since we do not know the shape of the coverage area for either fragment, we assume that each fragment covers the other in proportion to its alpha. For example, if \alpha_s = 0.7, the pixel is somehow divided into two areas, with 0.7 covered by the source fragment and 0.3 not. Barring any other knowledge, the destination fragment covering, say, \alpha_d = 0.6 will be proportionally overlapped by the source fragment. This formula has a geometric interpretation, shown in Figure 5.34.

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_173_0.png)

图 5.34. 一个像素和两个片段 s 和 d。通过沿不同轴对齐两个片段，每个片段按比例覆盖另一个片段，即它们不相关。两个片段覆盖的区域相当于 under 输出 alpha 值 \alpha_o = \alpha_s \alpha_d + \alpha_d。这相当于将两个区域相加，然后减去它们重叠的区域。

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_174_0.png)

图 5.35. 每次深度剥离通道绘制一个透明层。左侧是第一次通道，显示直接可见于眼睛的层。中间显示的第二层在每个像素处显示第二近的透明表面。在此情况下，为物体的背面。右侧的第三层是第三近透明表面的集合。最终结果可见第 624 页的图 14.33。[图片由 Louis Bavoil 提供。]

## 5.5.2 顺序无关透明度

The **under** equations are used by drawing all transparent objects to a separate color buffer, then merging this color buffer atop the opaque view of the scene using **over**. Another use of the **under** operator is for performing an order-independent transparency (OIT) algorithm as depth peeling [449, 1115]. Order-independent means that the application does not need to perform sorting. The idea behind depth peeling is to use two z-buffers and multiple passes. First, a rendering pass is made so that all surfaces’ z-depths, including transparent surfaces, are in the first z-buffer. In the second pass all transparent objects are rendered. If the z-depth of an object matches the value in the first z-buffer, we know this is the closest transparent object and save its RGBα to a separate color buffer. We also “peel” this layer away by saving the z-depth of whichever transparent object, if any, is behind the first z-depth and is closest. This z-depth is the distance of the second-closest transparent object. Successive passes continue to peel and add transparent layers using **under**. We stop after some number of passes and then blend the transparent image atop the opaque image. See Figure 5.35.

Several variants on this scheme have been developed. For example, Thibieroz [1763] gives an algorithm that works back to front, which has the advantage of being able to blend the transparent values immediately, meaning that no separate alpha channel is needed. One problem with depth peeling is knowing how many passes are sufficient to capture all the transparent layers. One hardware solution is to provide a pixel draw counter, which tells how many pixels were written during rendering; when no pixels are rendered by a pass, rendering is done. The advantage of using **under** is that the most important transparent layers—those the eye first sees—are rendered early on. Each transparent surface always increases the alpha value of the pixel it covers. If the

