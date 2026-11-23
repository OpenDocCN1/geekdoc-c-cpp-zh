

NV21的结构与早期彩色电视信号非常相似。Y首先出现，然后是U和V，分辨率降低。（U和V的分辨率不必像Y那样高，因为人眼对亮度变化的敏感度高于对颜色变化的敏感度。通过以降低分辨率提供U和V，NV21节省了空间，几乎没有可观察的图像质量损失。）

图12-3详细展示了NV21布局。该格式由NxN U像素数组组成，后跟N/2xN/2 V和U像素对数组，每对中V排在前面。所有像素均作为8位无符号字节存储，最小值为0x00，最大值为0xff。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_309_0.png)

在条码阅读中，你不关心颜色（使用相机预览图像中的颜色值将在下一章讨论），因此你可以忽略VU矩阵，并将相机预览图像视为NxN无符号字节数组。

查看ReadBarcode中onPreviewFrame()实现的代码，该代码使用输入相机预览图像。它首先使用相机参数来确定预览图像的尺寸：

```
Parameters cameraParameters = camera.getParameters();
int imageFormat = cameraParameters.getPreviewFormat();
if (imageFormat != ImageFormat.NV21) {
    Size size = camera.getParameters().getPreviewSize();
}
```

在条码阅读程序中，你尽可能灵活，允许用户水平或垂直读取条码。这意味着你必须从图像中按列或按行读取条码。水平读取图像值（按列）的代码很简单：

```
int i = 0;
for (nCol = nStartCol; nCol < nEndCol; nCol++) {
    int nValue = 0xff & (int) data[nRowOffset + nCol];
    nValues[i++] = nValue;
}
```

这段代码唯一有趣的地方在于，通过与掩码0xff进行按位与运算，将输入字节值转换为整数。这样做的原因是，图像字节值范围从0（十六进制0x00，黑色）到255（十六进制0xff，白色）。Java中的字节值是有符号的，因此如果直接将此值用作字节值，任何大于128（0x80）的值都会被符号扩展为负数——换句话说，大于128的亮度值会被误解。通过与0xff执行按位与运算，你可以移除符号扩展位，并将图像字节转换为无符号整数值。例如，如果图像值为0xff，它将在Java中被解释为有符号字节值-1，并转换为整数值-1，即0xffffff。将其与0xff进行按位与运算，得到整数值0x000000ff，即255，这是你计算所需的值。

你很快就会进行实际的条码搜索。如果水平方向未找到条码，则垂直重复搜索，按行获取图像值：

```
i = 0;
for (nRow = nStartRow; nRow < nEndRow; nRow++) {
    int nValue = 0xff & (int) data[nColOffset + nRow
    * width];
    nValues[i++] = nValue;
}
```

你可能注意到了此方法中对DebugImage的奇怪（不可用）调用。下一节将讨论这些内容。

## 在Android上调试图像处理程序

大部分情况下，Android出色的调试工具——模拟器以及能够进入在Android设备上运行的程序、检查变量等功能——对图像处理效果很好。然而，如果不控制正在处理的图像，几乎不可能调试图像处理程序。如果你尝试使用相机捕获的实时图像作为程序输入，要确保可靠、一致的输入数据就太困难了。此外，有时需要将人工图像输入图像处理程序进行测试。使用模拟器调试图像处理程序也非常困难，因为没有实时相机可用。

为此，你需要一种方法来捕获良好的测试图像，然后在测试运行期间替换它们。onPreviewFrame()通过使用DebugImage来实现这一点。DebugImage中的方法使你能够捕获相机预览图像并重复使用它，甚至可以用人工相机预览图像替换相机将提供的图像。

onPreviewFrame()使用两次对DebugImage方法的调用：

```
boolean bWrite = false, bRead = false;
if (bWrite) {
    DebugImage.writeGrayImage(data, width, height,
    "barcode.png");
}
if (bRead) {
    data = DebugImage.readGrayImage(width, height,
    "barcode.png");
}
```

DebugImage中的两个方法（均为静态，使其易于插入程序）是：

```
boolean writeGrayImage(byte[] bData,
int nWidth, int nHeight, String szFilename)
```

和

```
byte[] readGrayImage(Integer nWidth, Integer nHeight, String szFilename)
```

你可以使用writeGrayImage()方法将所选的灰度图像写入Android文件系统。你所要做的就是在调试器中，在bWrite的条件测试之前设置一个断点，并在拥有良好测试图像时将值设置为true（当然，你也可以通过在应用程序源代码中将值设置为true，或通过调试按钮来实现这一点）。一旦图像位于Android文件系统中，你就可以将其上传到PC并详细检查，甚至可以修改它以生成最佳测试数据。你可以通过将bRead值设置为true（无论是在调试器中还是通过编辑代码），简单地用此图像替换相机预览图像。

应当注意的是，这些例程远非快速。它们仅旨在用于调试目的。使用这些例程读取和写入图像，比在设备上捕获和显示分辨率高得多的图像，或将其写入SD卡要慢得多。这是因为将压缩图像写入SD卡的Android例程已针对硬件支持进行了优化。

请注意，writeGrayImage()和readGrayImage()仅读取和写入NV21相机预览图像的灰度分量。下一章将讨论处理颜色分量。

现在让我们回到讨论条码的检测和解码。

## 检测条码

EAN13BarcodeID类提供了一个名为searchForBarcode()的方法，该方法在图像值的一维数组中搜索条码。searchForBarcode()利用一些重要的图像处理概念来查找条码：

- 局部阈值处理
- 多分辨率图像处理

查看这些概念在searchForBarcode()中是如何应用的。

人眼在补偿照明变化方面表现出色，因此你可以观察一个被阳光明亮照亮的场景，同时仍能分辨出阴影中的物体——尽管来自阳光下物体的光线比来自阴影中物体的光线强几个数量级。事实上，人眼做得如此之好，以至于你都意识不到场景中存在多大的变化。但是，当你试图教计算机进行图像处理时，就会显而易见我们的眼睛做了多么了不起的工作。相机捕获的图像值范围非常窄（0到255），且呈线性分布。当你观察相机拍摄的图像时，即使是一张白纸的图像，你也会看到亮度的显著变化，这是照明变化的结果，尽管白纸在你眼中看起来是完美的白色。你需要找到方法来忽略这些不重要的亮度变化，以便找到你要寻找的东西。

像Android设备中使用的相机那样，相机通过改变捕获图像的传感器曝光时间来补偿场景中的亮度变化——更长的曝光时间会提供更高的光敏感度。你可能注意到，当从拍摄明亮场景切换到较暗场景时，相机需要一秒钟左右来调整这一点。但这只影响整体场景亮度；你需要做更多工作来处理场景内部的亮度变化。例如，条码的一侧可能比另一侧亮得多。如果你在整个条码上使用“白色”和“黑色”的恒定定义，你可能无法分辨出一侧或另一侧的条形，因为它们看起来会全白或全黑。

searchForBarcode()使用一种简单的局部平均技术，将每个像素的亮度与其周围像素的平均亮度进行比较，以确定它是白色条还是黑色条。如果亮度大于局部平均值，则为白色；否则为黑色。局部平均值的高效计算方法是先计算一行中像素的累积和：

```
int[] nCumulativeSum = new int[nValues.length];
nCumulativeSum[0] = nValues[0];
for (int i = 1; i < nValues.length; i++) {
    nCumulativeSum[i] = nCumulativeSum[i - 1] + nValues[i];
}
```

nCumulativeSum[i]随后包含像素0、1、...、i的和。要计算任何一系列像素的和，例如从i+1到j，你只需计算nCumulativeSum[j]和nCumulativeSum[i]之间的差值即可。因此，要计算给定像素i周围像素的平均值，你只需取nCumulativeSum中适当值的差值，然后除以平均值中的像素数量。这提供了一种简单、快速的方法来计算局部阈值：

```
int nPixelValue = nPixelSum / nPixCount;
int nLocalAverage = (nCumulativeSum[nEnd] - nCumulativeSum[nStart])
    / (nEnd - nStart);
if (nPixelValue > nLocalAverage) {
    bCompressed[j++] = 0;
} else {
    bCompressed[j++] = 1;
}
```

searchForBarcode()中使用的另一个图像处理概念是多分辨率处理数据。你不知道条码距离相机有多近。为了调整这一点，你使用局部阈值处理，将图像行压缩为一系列白色或黑色的基本条（0或1值），先每个基本条取一个像素，然后每个基本条取两个像素，以此类推。这是以简单的方式完成的：

```
// this is the number of pixels we look left and right to determine
final int LOCAL_THRESH = 32;
for (int nPixelsPerBar = 1;
     nPixelsPerBar < nValues.length / TotalWidth;
     nPixelsPerBar++) {
    int nPixVal = 0, nPixCount = 0, j = 0;
    byte[] bCompressed = new byte[nValues.length];
    for (int i = 0; i < nValues.length; i++) {
        nPixVal += nValues[i];
        nPixCount++;
        if (nPixCount == nPixelsPerBar) {
            int nEnd = Math.min(nValues.length - 1,

