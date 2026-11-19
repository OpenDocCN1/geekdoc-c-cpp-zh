

这些组合中的任何一种也是一种仿射变换。

AffineTransform 在计算机中由一个 3x3 矩阵表示，其细节我们通常会忽略。有兴趣的读者可以查看 Application Programming Interface (API) 页面了解一些详细信息，或者考虑修读图形学课程，该课程应涵盖矩阵变换在 2-D 和 3-D 图形中的应用细节。当你调用 new AffineTransform() 时，你会得到一个恒等变换。这是一种不改变任何内容的变换，由恒等矩阵表示。有传递参数的选项，可以让你以所需的任何方式构建变换矩阵。

通常，你不希望深入到矩阵元素的层面。通常你希望能够指定想要多少旋转或平移。有许多方法可以调用来精确地做到这一点。

- AffineTransform.getRotateInstance(theta:Double)
- AffineTransform.getRotateInstance(theta:Double, anchorx:Double, anchory:Double)
- AffineTransform.getScaleInstance(sx:Double, sy:Double)
- AffineTransform.getShearInstance(shx:Double, shy:Double)
- AffineTransform.getTranslateInstance(tx:Double, ty:Double)

这些方法返回生成指定变换的 AffineTransform 实例。对于旋转，角度 theta 应以弧度给出。

AffineTransform 也可以组合。这可以通过 concatenate(tx:AffineTransform) 方法以通用方式完成。还有方法可以构建更复杂的变换。

- rotate(theta:Double)
- rotate(theta:Double, anchorx:Double, anchory:Double)
- scale(sx:Double, sy:Double)
- shear(shx:Double, shy:Double)
- translate(tx:Double, ty:Double)

这些方法会修改可变的 transform 对象，以包含这个新变换。需要注意的是，Graphics2D 对象整体上也有几乎相同的方法。调用这些方法会将这些更改应用于正在用于绘制的 AffineTransform。

为了说明变换可以做什么，我们将在运行中的示例中添加一行代码。

```
g.rotate(math.Pi/4)
```

这一行应在绘制 QuadCurve 之后、绘制 String 之前插入。添加此内容的结果如图 12.6 所示。注意 String 的方向已发生变化。此版本的 rotate 围绕原点进行旋转，默认情况下原点位于左上角。我们将其旋转了 π/4 弧度，即 45 度。

![](img/ac77fa5629f6b6775571d77945ea990e_330_0.png)

图 12.6：此图显示在绘制 String 之前进行旋转时会发生什么。

## 12.3 图像

使用 Graphics2D 对象绘图时，必须绘制到某个目标上。到目前为止，这个目标始终是显示在屏幕上的 Panel。然而，这不是唯一的选择，我们也可以绘制到图像上。Java 中的 Image 类型非常通用和灵活，但大多数时候我们会用它来表示基于栅格的图形。栅格是由称为像素（picture element 的缩写）的小点组成的 2-D 数组。如今，像素一词用得相当广泛，作为兆像素（megapixel）术语的一部分，可用于描述数码相机或图形显示器的分辨率。

### 12.3.1 BufferedImage

java.awt.image.BufferedImage 是 Java 库中主要的基于栅格的图像。要创建空白图像，可以调用 new BufferedImage(width:Int, height:Int, imageType:Int)。宽度和高度以像素为单位。imageType 可以是 BufferedImage 中定义的许多不同值之一。为我们的目的，我们将始终使用 BufferedImage.TYPE_INT_ARGB。这种类型通过将 alpha、红、绿、蓝值打包到单个 Int 中，为你提供广泛的颜色范围和完全的透明度可能性。你可以在 API 中查找其他可用类型以及 BufferedImage 的其他构造函数，但在这本书中，我们将限制在这些可能性之内。

```
val img = new BufferedImage(500, 500, BufferedImage.TYPE_INT_ARGB)
```

一旦你有了图像，下一个问题是可以用它做什么。你可以在 BufferedImage 上调用许多不同的方法。我们认为最重要的方法如下。

- createGraphics:Graphics2D - 返回可用于绘制到此图像的 Graphics2D 类型对象。
- getHeight:Int - 返回图像的高度（以像素为单位）。
- getRGB(x:Int, y:Int):Int - 返回位置 (x, y) 处像素的打包 ARGB 值。这有助于确定图像中某些位置的内容。此值可以与你自己打包的 Int 或十六进制字面量进行比较。不过，它也可以与 Color 类型中 getRGB 方法的结果进行比较。
- getSubimage(x:Int, y:Int, w:Int, h:Int):BufferedImage - 返回从此图像的矩形区域提取的新图像。
- getWidth:Int - 返回图像的宽度（以像素为单位）。
- setRGB(x:Int, y:Int, rgb:Int) - 将在指定 (x, y) 位置设置 ARGB 值。你可以打包自己的 ARGB 值，使用十六进制，或使用 Color 类型中的 getRGB 方法。因此，要将左上角像素设为黑色，你可以这样做：img.setRGB(0,0,Color.black.getRGB)。

createGraphics 方法可能是最重要的，因为它会返回一个 Graphics2D 对象，你可以使用它以与我们在屏幕面板上绘图相同的方式绘制到图像上。当你想确切知道某个像素是什么，或希望完全控制像素绘制成什么颜色时，getRGB 和 setRGB 方法也非常有用。

请注意，ARGB 值为 0 是完全透明的黑色。因此，如果将图像中所有像素都设置为 0，图像将是透明的。这样，你可以在其上绘制内容，而如果将该图像绘制在其他内容之上，就不会在周围出现背景。

### 12.3.2 读取和写入图像

除了创建空白图像外，你通常还希望能够从文件读取图像。在某些情况下，将图像保存回文件也很有用。这两项活动都可以使用 `javax.imageio.ImageIO` 类型轻松完成。对于读取，有两个值得关注的方法。

- ImageIO.read(input : java.io.File) : BufferedImage
- ImageIO.read(input : java.net.URL) : BufferedImage

第一个方法应传入一个 File 对象，类似于我们之前使用 Scanner 所做的。这将从指定文件中读取以标准格式（如 JPEG、GIF 或 PNG）编码的图像。

第二个方法基本上做同样的事情，但不是从文件读取。此方法将从 URL 读取图像数据，因此它可以位于网络上的另一台机器上。出于显而易见的原因，URL 类是 `java.net` 包的一部分。你可以使用 `new URL(spec : String)` 创建一个新的 URL 对象。spec 应该是一个格式与在浏览器中相同的 URL。

读取文件后，你可以使用 `Graphics2D` 对象将其绘制出来，以包含在屏幕上显示的内容中。你也可以调用 `createGraphics` 来获取 `Graphics2D` 对象，从而允许你在此图像上绘制以进行某种编辑。编辑完成后，你可能希望将其写回磁盘。你可以通过调用 `ImageIO.write(in : RenderedImage, formatName : String, output : File) : Boolean` 来实现这一点。`BufferedImage` 是 `RenderedImage` 的一种类型。`formatName` 是一个 String，包含你想要用于文件的格式类型的非正式名称。要查看计算机和已安装软件支持的所有格式，可以运行 `ImageIO.getFormatNames : Array[String]`。

### 12.3.3 双缓冲

即使在绘制到面板的情况下，使用图像通常也是明智的。这种技术称为双缓冲，它可以提高性能并减少动画中的闪烁。当你绘制到传递给 `paint` 方法的 `Graphics2D` 对象时，你绘制的内容会逐个元素显示在屏幕上。通常这种情况发生得非常快，用户永远不会注意到。但是，如果绘制中有大量元素，或者你为动画频繁重绘，这可能会可见并导致图像闪烁。为了加快速度并消除闪烁，你可以创建一个与 `Panel` 大小相同的 `Image`，在 `Image` 上进行绘制，然后将该 `Image` 绘制到 `Panel`。以下代码显示了这样的 `Panel` 可能是什么样子。

```
val panel = new Panel {
var img : BufferedImage = null
```

