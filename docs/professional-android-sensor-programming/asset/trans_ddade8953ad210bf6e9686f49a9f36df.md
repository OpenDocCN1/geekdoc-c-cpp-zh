

- WHITE_BALANCE_SHADE
- WHITE_BALANCE_TWILIGHT
- WHITE_BALANCE_WARM_FLUORESCENT

除非在您对场景非常了解的特定情况下，否则最好保留默认白平衡设置（`WHITE_BALANCE_AUTO`，如果支持），因为您通常不知道环境光是什么。如果您非常在意颜色，应该使用算法白平衡来尝试补偿相机自动设置可能无法检测到的光照变化。如果没有补偿，颜色可能会偏向光线的颜色，因此难以识别。后面将讨论一些此类技术。

## 高级对焦和测光设置

更高级的相机允许定义图像中的特定区域来控制对焦和曝光，以便获得感兴趣区域的最佳图像。

我们将把这些设置的选择留给专业摄影师，他们在拍摄场景的最佳图像时会使用类似的设置。您的程序可能无法访问选择适当设置所需的信息。

## 场景模式

一些相机允许您使用“场景模式”来选择白平衡、对焦、测光和闪光灯等预设值的集合。这样，无论您是在拍摄人像、在黑暗的剧院里，还是在派对上，都能拍摄出最佳照片。Android 中可用的场景模式如下：

- SCENE_MODE_ACTION
- SCENE_MODE_AUTO
- SCENE_MODE_BARCODE
- SCENE_MODE_BEACH
- SCENE_MODE_CANDLELIGHT
- SCENE_MODE_FIREWORKS
- SCENE_MODE_LANDSCAPE
- SCENE_MODE_NIGHT
- SCENE_MODE_NIGHT_PORTRAIT
- SCENE_MODE_PARTY
- SCENE_MODE_PORTRAIT
- SCENE_MODE_SNOW
- SCENE_MODE_SPORTS
- SCENE_MODE_STEADYPHOTO
- SCENE_MODE_SUNSET
- SCENE_MODE_THEATRE

您将在后面的条形码示例程序中了解如何使用场景模式。如果已知要捕获的图像类型，则最好在可用时使用适当的场景模式，因为您可以期望相机制造商为该场景类型做出了合理的选择。例如，SCENE_MODE_FIREWORKS 会关闭闪光灯并设置最大曝光时间。SCENE_MODE_PARTY 会将闪光灯设置为 FLASH_MODE_RED_EYE，并设置对焦参数以拍摄人像和合影。

## GPS

在 Android 中捕获并存储在文件中的图像包含嵌入的 GPS 坐标，这对于与 Web 上的地图应用集成很有用。setGps* 调用使您能够控制写入图像的 GPS 值。

## 颜色效果

出于娱乐目的，一些相机允许以各种方式操作图像中的颜色值，例如赋予一切棕褐色调，或使其看起来像照片底片。这些模式对于本章的目的来说用处不大。

## 创建一个简单的条形码阅读器

现在是时候享受乐趣并构建一个有趣的图像处理应用程序了。当您的应用程序试图解释某个“希望”被解释的东西时，图像处理要容易得多，而使用图像处理技术设计用于解释的最常见事物是条形码。BarcodeReaderActivity 是一个完整的应用程序，它捕获相机预览图像，对其进行解码，并尝试从中读取 EAN-13 条形码（最常见的条形码类型）。

BarcodeReaderActivity 包含四个先前未讨论过的有趣特性：

- 解码条形码
- 自动对焦
- 处理（而不仅仅是显示）相机预览图像
- 检测条形码并将其提取以进行解码

以下各部分将逐一探讨这些特性。

## 了解条形码

您在许多产品上都见过条形码。最常见的条形码类型是一维条形码，由若干垂直的黑白条纹组成。EAN-13 条形码（正式名称为国际物品编号，最初“International”意为“European”）编码 13 位十进制数字。它们是美国使用的通用产品代码（UPC）条形码的超集，因此示例条形码阅读器也适用于 UPC 代码。此类条形码通常用于通过编号识别产品。

在 EAN-13 条形码中，除了第一位（稍后讨论）之外，每个数字都用七个垂直条（此处及代码注释中称为基本条）编码，每个条可以是白色或黑色。条之间没有间距，因此两个相邻的同色条看起来像一个宽条。每个数字有两种不同的编码，一种是偶校验（即黑色条纹数为偶数），另一种是奇校验。

例如，数字 0 的奇校验编码模式为 0001101，其中 0 代表白色条，1 代表黑色条。如图 12-2 所示。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_303_0.png)

图 12-2: 零的奇校验条形码

BarcodeReader 在 Ean13Barcode1D 类中保存了描述 EAN-13 条形码的所有信息。不同奇校验数字的数字代码存储在 HashMap 中，如清单 12-9 所示。

### 清单 12-9: 奇校验数字代码

```java
/* The odd parity left (character set A) barcodes for the ten digits are:
0 = 3-2-1-1 = 0001101 = 0x0d
1 = 2-2-2-1 = 0011001 = 0x19
2 = 2-1-2-2 = 0010011 = 0x13
3 = 1-4-1-1 = 0111101 = 0x3d
4 = 1-1-3-2 = 0100011 = 0x23
5 = 1-2-3-1 = 0110001 = 0x31
6 = 1-1-1-4 = 0101111 = 0x2f
7 = 1-3-1-2 = 0111011 = 0x3b
8 = 1-2-1-3 = 0110111 = 0x37
9 = 3-1-1-2 = 0001011 = 0x0b
*/
mhOddLeft = new HashMap<Integer, Character>();
mhOddLeft.put(0x0d, '0');
mhOddLeft.put(0x19, '1');
mhOddLeft.put(0x13, '2');
mhOddLeft.put(0x23, '4');
mhOddLeft.put(0x3d, '3');
mhOddLeft.put(0x31, '6');
mhOddLeft.put(0x2f, '5');
mhOddLeft.put(0x3b, '7');
mhOddLeft.put(0x37, '8');
mhOddLeft.put(0x0b, '9');
```

### 变量命名约定

关于本及后续代码中使用的变量命名约定的简要说明：前缀 n 表示该变量是成员变量或字段，随后的小写字符指示变量的类型，n 表示 int，sz 表示 string，b 表示 byte，h 表示 HashMap，以此类推。

EAN-13 条形码由两组六个单独数字条形码组成，前后排列，并带有一些额外的装饰来标记条形码的开头、中间和结尾。

Ean13Barcode1D 在 public static final 变量中描述了条形码的整体结构：

开头和结尾的三条图案，由一个黑色条、一个白色条和一个黑色条组成：

```java
public static final int LEFT_WIDTH = 3; // number of elementary bars in the
                                          // left-side pattern
public static final int RIGHT_WIDTH = 3; // number of elementary bars in
                                           // the right-side pattern
```

中间的五条图案，由交替的白色和黑色条组成，并以黑色条开头和结尾，用于分隔两组六个数字：

```java
public static final int MID_WIDTH = 5; // number of elementary bars in the
                                         // middle pattern
```

整个条形码周围保证留有一些空白。这就是为什么在图像中搜索条形码时，您可以寻找一些空白，后跟开头和结尾的黑-白-黑图案。

EAN-13 条形码中存在以下三种复杂情况：

- 隐含的第一位数字，它在模式左半部分的数字校验中编码（但左半部分的第一位数字始终保证具有奇校验）。
- 条形码中的最后一位是校验位，其值由基于其他数字的简单计算确定。
- 模式的右半部分仅使用奇校验编码，并且白色和黑色条被反转。

以下各部分将探讨 Ean13Barcode1D 如何处理每种复杂情况。

## 校验与隐含的第一位数字

在解码条形码左半部分时，您会在 decodeBarcode() 方法中检测并记录每个数字的校验。此时，bStripes 是图像的二进制编码（0 = 黑色，1 = 白色），nCurr 是 bStripes 中当前正在解释的条纹位置的索引：

```java
for (int nDigit = 0; nDigit < LEFT_DIGITS; nDigit++) {
    int nSum = 0;
    // build an index into digitCodes for this pattern
    for (int i = 0; i < DIGIT_WIDTH; i++) {
        nSum = nSum * 2 + bCompressed[nCurr++];
    }
    if (nDigit == 0) {
        // in EAN-13 the first digit always has odd parity
        if (mbOddLeft.containsKey(nSum)) {
            sbBarcode.append(mbOddLeft.get(nSum));
            nLeftParity = 1;
        } else {
```

