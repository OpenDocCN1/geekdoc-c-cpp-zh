

new Copy();
new GaussFilter(10);
new GraySub();
/* Create Sequence */
Sequence seq = new Sequence(lad);
seq.add(new GrayHistEq());

整个序列可以简单地通过执行：

```
seq.push(imageIn);
if (seq.isEmpty()) {
// error, no output
}
Image imageOut = seq.getFront();
```

当然，一旦像这样构建了一个Ladder，就可以反复用来处理图像，就像Sequence一样。

既然你了解了JJIL的结构，退后一步，看看如何将使用JJIL的图像处理集成到旨在检测Android徽标的Android应用程序中。

## JJIL与检测Android徽标

作为一个简单的示例，编写一个程序来检测图像中的Android徽标，依据徽标的颜色和紧凑性。从你在第12章开发的简单ReadBarcode程序开始，展示如何将JJIL集成到onPreviewFrame()方法中以显示徽标的位置。

从简单的方法开始——太简单而无法很好地工作，但这是一个开始：

- 1. 获取一张彩色图像。
- 2. 查找接近绿色的像素。
- 3. 找到这些像素的最大连通区域。
- 4. 你已经找到了徽标。在其周围绘制一个绿色矩形。

我在DetectLogo中构建了一个开发此图像处理程序的简单框架，如图13-5所示。你将把它作为开发其他图像处理程序的基础。它在顶部窗口中显示相机预览图像，并提供另一个屏幕区域来显示处理后的图像和任何结果。你使用一个派生自ImageView的类（称为LogoView）来显示图像位图和任何处理结果——在此例中，是一个绿色矩形，显示你认为徽标所在的位置。

快速查看一些用于调试图像处理程序的工具。就像在上一章中，你提供了一种读写灰度图像以进行调试的方法，在这里，你在DebugImages.writeNv21Image和DebugImages.readImageNv21中提供了一种读写彩色图像的方法。它们执行Android中使用的YUV颜色空间与你进行处理的RGB颜色空间之间所需的转换。RGB与Android的YUV之间转换的实际代码在jjil.android.AndroidColors中给出。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_327_0.png)

图13-5：DetectLogo

查看DetectLogo中的图像处理管道，看看前面的每个步骤是如何实现的。主要图像处理是在你在构造函数中设置的管道中完成的：

```
RgbAbsDiffGray radg = new RgbAbsDiffGray(Color.GREEN);
Gray8Threshold gtb = new Gray8Threshold(-48, true);
mSeqThreshold = new Sequence(radg);
mSeqThreshold.add(gtb);
```

mSeqThreshold有两个步骤：使用RgbAbsDiffGray计算RGB像素颜色与目标颜色之间的差异，在此例中为绿色（因为Android徽标是绿色的）。这被输出为一个Gray8Image，其中Byte.MIN_VALUE（即-128）表示零差异，Byte.MAX_VALUE表示最大差异。管道中的下一阶段使用Gray8Threshold将此图像在-48处进行阈值处理，传递（即设置为255）所有小于阈值的像素，并将大于阈值的像素设置为0（黑色）。（-48的值是通过实验选择的——它分离了图像的绿色部分。）结果类似于图13-5下半部分所示：注意Android徽标的绿色部分以及绿色苹果如何显示为斑块。

你只需将输入图像推入管道来处理它：

```
mSeqThreshold.push(rgb);
Image imThresholded = mSeqThreshold.getFront();
```

然后将生成的阈值图像传递给mGbcc，一个Gray8ConnComp类型的对象，以计算图像的连通分量：

```
mGbcc.push(imThresholded);
```

连通分量是查找徽标的关键步骤（就像在许多图像处理程序中一样），因为它将图像转换为一小组区域。输入图像中的每个连通像素斑块最终都成为Gray8ConnComp输出中的一个独立项目。输出还按大小（连通像素数量）排序，因此你可以非常简单地选择最大的连通区域并获取其边界矩形：

```
if (mGbcc.getComponentCount() > 0)
{
    Rect r = mGbcc.getComponent(0);
}
```

此边界矩形被传递给LogoView对象以供显示。

在深入算法之前，先尝试运行该程序。你可以通过单击图书应用中的“Detect Logo”按钮来运行它。你可能会注意到两点：1）它慢得像糖浆；2）它效果不太好。

该程序速度的根本问题是它在处理能力有限的计算机上处理大图像。智能手机的性能远不及现代台式计算机——考虑到设计师必须应对的所有限制，你也不应该指望它们如此。但是，事实上，它们确实拥有足够的图像处理能力。如果你看图像处理的历史，台式机在20世纪80年代初开始在实时系统的图像处理中发挥重要作用——而智能手机的处理能力可与20世纪80年代初台式机上可用的处理能力相媲美，在许多情况下甚至更强。问题出在哪里？

简单地说，问题是你正在处理的图像对于当前任务来说太大了。当台式机在20世纪80年代接管图像处理时，它们处理的图像大小为512×512甚至256×256（这是当时电子相机能够生成的全部）。Android相机生成的图像要大得多。你必须限制图像大小，才能在Android应用程序中实现所需的速度。

### 选择合适的图像大小

要用简单粗暴的方法检测Android徽标，你不需要高分辨率图像。事实上，因为你并不关注徽标的内部结构，图像稍微模糊一点也没关系——高分辨率图像反而会拖慢你的速度。因此，你需要尽可能减小图像大小，以便快速处理图像。

你有多种方法来做到这一点。最明显的方法，因为你正在使用相机的图像预览功能，就是设置适当的预览大小。将DetectLogoActivity的switchCamera()方法更改为ManageCameraPasterActivity中使用的版本：

```
Camera.Parameters cameraParameters = mCamera.getParameters();
List<Size> sizes = cameraParameters.getSupportedPreviewSizes();
int width = Integer.MAX_VALUE, height = Integer.MAX_VALUE;
for (int i=0; i<sizes.size(); i++) {
    Size s = sizes.get(i);
    if (s.width < width) {
        width = s.width;
        height = s.height;
    }
}
cameraParameters.setPreviewSize(width, height);
mCamera.setParameters(cameraParameters);
```

这段代码读取相机可用的预览大小，并选择宽度最小的那个，这通常会给你最小的可用图像大小。

现在DetectLogoFaster将相机预览大小设置为尽可能小，但它仍然太大。为什么？嗯，使用我测试这段代码的设备，相机可用的预览大小为1280 x 720、960 x 544、800 x 400、640 x 480和480 x 320。即使是480 x 320的图像也有153,600个像素。这要处理的像素太多了！

减小图像大小的另一种方法是使用图像处理操作，例如平均值。你将在DetectLogoFaster中这样做。看看这里使用的图像处理管道：

```
RgbAbsDiffGray radg = new RgbAbsDiffGray(Color.GREEN);
Gray8Reduce g8r;
try {
    g8r = new Gray8Reduce(2,2);
} catch (Error e) {
    return;
}
// then pass all pixels less than -84
Gray8Threshold g8t = new Gray8Threshold(-84, true);
// Now build the pipeline
mSeqThreshold = new Sequence(radg);
mSeqThreshold.add(g8r);
mSeqThreshold.add(g8t);
```

你之前已经看到如何使用JJIL构建图像处理管道，所以简单来说，这个管道首先使用RgbAbsDiffGray将每个彩色像素的颜色与绿色进行比较（当然，它是绿色，因为你正在寻找绿色的Android徽标），它计算指定颜色与每个像素之间在颜色空间中的差异的绝对值。这被作为一个有符号字节值返回，偏移量为-128。然后你使用Gray8Reduce对这个字节图像进行平均，将其水平和垂直方向的大小减小两倍。然后你使用Gray8Threshold以固定阈值（-84）对图像进行阈值处理。这将绿色像素变为白色，使其易于检测，并将其他所有内容设置为黑色，使其易于忽略。

现在DetectLogoFaster正在应用两种提高速度的技术——选择最适合任务的最接近的图像大小，以及在计算上减小图像大小。但它仍然不够快。你还能做什么？

如果Android操作系统能给我们提供一种使用硬件加速更改图像大小的好方法就好了——但它没有，至少目前没有（暗示，暗示）。你只能自谋出路。

首先，修改Nv212RgbImage中NV21到RgbImage的转换例程，使其一开始就不会创建一个过大的RgbImage。请记住，NV21图像以Y亮度平面一半的分辨率对V和U颜色平面进行子采样。将getRgbImage()更改为返回按颜色平面分辨率而非亮度平面分辨率采样的图像，getRgbImageReduced()就是这样做的：

```
public static RgbImage getRgbImageReduced(byte[] data, int width, int height) {
    RgbImage rgb = new RgbImage(width / 2, height / 2);
    int nvOffset = width * height;
    for (int i = 0; i < height; i += 2) {
        for (int j = 0; j < width; j += 2) {
            int nv = 0xff & data[i * width + j];
            nv += 0xff & data[i * width + j + 1];
```

