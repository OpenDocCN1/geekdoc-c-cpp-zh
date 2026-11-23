

这些值被重新设置为该平均值，从而洗掉了颜色，只留下亮度相似的灰色取而代之。然后将数据数组重新赋值给 imageData 对象。之后，调用 putImageData() 方法将图像数据绘制回画布。结果是图像的灰度版本。

当然，灰度并不是通过操作原始像素值可以实现的唯一类型的滤镜。有关使用原始图像数据创建滤镜的更多信息，请参阅 Ilmari Heikkinen 撰写的“使用 Canvas 制作图像滤镜”（www.html5rocks.com/en/tutorials/canvas/imagefilters/）。

> 只有在画布未因加载跨域资源而“脏”的情况下，图像数据才可用。当画布为“脏”时尝试访问图像数据会导致 JavaScript 错误。

## 合成

有两个属性适用于在 2D 上下文中进行的所有绘制：globalAlpha 和 globalCompositeOperation。globalAlpha 属性是 0 到 1 之间（包含 0 和 1）的数字，用于指定所有绘制的 alpha 值。默认值为 0。如果即将进行的所有绘制都应使用相同的 alpha 值，请将 globalAlpha 设置为适当的值，执行绘制，然后将 globalAlpha 重新设置为 0。例如：

```
//draw a red rectangle
context.fillStyle = "#ff0000";
context.fillRect(10, 10, 50, 50);

//change the global alpha
context.globalAlpha = 0.5;

//draw a blue rectangle
context.fillStyle = "rgba(0,0,255,1)";
context.fillRect(30, 30, 50, 50);

//reset
context.globalAlpha = 0;
```

在此示例中，一个蓝色矩形被绘制在红色矩形之上。由于在绘制蓝色矩形之前将 globalAlpha 设置为 0.5，因此它变得半透明，从而可以透过蓝色看到红色矩形。

globalCompositeOperation 属性指示新绘制的形状应如何与上下文中已存在的图像合并。此属性是以下之一的字符串值：

- `source-over`（默认值）— 新绘制的内容绘制在现有图像之上。
- `source-in` — 新绘制的内容仅在与现有图像重叠的地方绘制。其他所有内容都变为透明。
- `source-out` — 新绘制的内容仅在不与现有图像重叠的地方绘制。其他所有内容都变为透明。
- `source-atop` — 新绘制的内容仅在与现有图像重叠的地方绘制。现有图像在其他地方不受影响。
- `destination-over` — 新绘制的内容绘制在现有图像下方，仅通过先前透明的像素可见。
- `destination-in` — 新绘制的内容绘制在现有图像下方，且两个图像不重叠的所有位置都变为透明。
- `destination-out` — 新绘制的内容擦除与其重叠的现有图像部分。
- `destination-atop` — 新绘制的内容绘制在现有图像后方。在没有与新绘制内容重叠的地方，现有图像变为透明。
- `lighter` — 新绘制的内容通过将其值与现有图像值相结合来创建更亮的图像。
- `copy` — 新绘制的内容擦除现有图像并完全替换它。
- `xor` — 新绘制的内容通过将图像数据与现有图像进行 XOR 运算来绘制。

这些合成操作的描述很难用文字或黑白图像来表示。要更好地演示每个操作，请参阅 https://developer.mozilla.org/samples/canvas-tutorial/6_1_canvas_composite.html。建议在 Internet Explorer 9+ 或 Firefox 4+ 中访问此网站，因为它们具有最完整的 canvas 实现。以下是一个简单示例：

![](img/aa3758c8bb399783ef1ddf650540c2c3_611_0.png)

//draw a red rectangle
context.fillStyle = "#ff0000";
context.fillRect(10, 10, 50, 50);

//set composite operation
context.globalCompositeOperation = "destination-over";

//draw a blue rectangle
context.fillStyle = "rgba(0,0,255,1)";
context.fillRect(30, 30, 50, 50);
```

2DGlobalCompositeOperationExample01.htm

尽管蓝色矩形通常会被绘制在红色矩形之上，但将 `globalCompositeOperation` 更改为 "destination-over" 意味着红色矩形实际上最终位于蓝色矩形之上。

使用 `globalCompositeOperation` 时，请务必在各种浏览器中进行测试。这些操作在跨浏览器实现中仍然存在显著差异。Safari 和 Chrome 对这些操作仍有几个问题，可以通过访问先前提到的 URL 并将其渲染效果与 Internet Explorer 或 Firefox 进行比较来查看。

## WebGL

WebGL 是画布的 3D 上下文。与其他 Web 技术不同，WebGL 并非由 W3C 制定规范。相反，Khronos Group 正在开发该规范。根据其网站，“Khronos Group 是一个非营利性、会员资助的联盟，致力于为各种平台和设备上的并行计算、图形和动态媒体创建免版税的开放标准。”Khronos Group 还参与了其他图形 API 的开发，例如 OpenGL ES 2.0，它是浏览器中 WebGL 的基础。

OpenGL 等 3D 图形语言是复杂的主题，超出了本书涵盖所有概念的范围。建议熟悉 OpenGL ES 2.0 才能使用 WebGL，因为许多概念可以直接映射。

本节假设读者具备 OpenGL ES 2.0 概念的工作知识，并仅尝试描述 OpenGL ES 2.0 的某些部分在 WebGL 中是如何实现的。有关 OpenGL 的更多信息，请访问 www.opengl.org；有关一系列出色的 WebGL 教程，请访问 www.learningwebgl.com。

### 类型化数组

由于 WebGL 涉及需要可预测精度的复杂计算，标准 JavaScript 数字无法使用。相反，WebGL 引入了类型化数组的概念，即其元素被设置为特定类型值的数组。

类型化数组的核心是一种称为 ArrayBuffer 的类型。ArrayBuffer 对象表示内存中指定数量的字节，但不指定如何处理这些字节的类型。使用 ArrayBuffer 所能做的只是分配一定数量的字节供使用。例如，以下代码分配 20 个字节：

```
var buffer = new ArrayBuffer(20);
```

创建 ArrayBuffer 后，你只能通过访问 byteLength 属性来获取对象本身包含的字节数：

```
var bytes = buffer.byteLength;
```

虽然 ArrayBuffer 对象本身并不有趣，但它对 WebGL 的使用至关重要，并且在使用视图时会变得更加有趣。

### 视图

数组缓冲区视图是使用数组缓冲区内字节的一种特定方式。最通用的视图是 DataView，它允许你选择 ArrayBuffer 中的一个字节子集。为此，请创建 DataView 的新实例，并传入 ArrayBuffer、可选的起始字节偏移量以及可选的要选择的字节数。例如：

```
//create a new view over the entire buffer
var view = new DataView(buffer);
```

```
//create a new view starting with byte 9
var view = new DataView(buffer, 9);
//create a new view going from byte 9 to byte 18
var view = new DataView(buffer, 9, 10);
```

实例化后，DataView 分别在 byteOffset 和 byteLength 属性中保存字节偏移量和长度信息：

```
alert(view.byteOffset);
alert(view.byteLength);
```

这些属性让你以后可以轻松检查视图。你还可以通过 buffer 属性获取数组缓冲区。

对 DataView 的读取和写入是通过一系列基于所处理数据类型的 getter 和 setter 方法完成的。下表列出了支持的数据类型及其关联方法：

| 数据类型 | 获取方法 | 设置方法 |
|---|---|---|
| 有符号 8 位整数 | getInt8(byteOffset) | setInt8(byteOffset, value) |
| 无符号 8 位整数 | getUint8(byteOffset) | setUint8(byteOffset, value) |
| 有符号 16 位整数 | getInt16(byteOffset, littleEndian) | setInt16(byteOffset, value, littleEndian) |
| 无符号 16 位整数 | getUint16(byteOffset, littleEndian) | setUint16(byteOffset, value, littleEndian) |
| 有符号 32 位整数 | getInt32(byteOffset, littleEndian) | setInt32(byteOffset, value, littleEndian) |
| 无符号 32 位整数 | getUint32(byteOffset, littleEndian) | setUint32(byteOffset, value, littleEndian) |
| 32 位浮点数 | getFloat32(byteOffset, littleEndian) | setFloat32(byteOffset, value, littleEndian) |
| 64 位浮点数 | getFloat64(byteOffset, littleEndian) | setFloat64(byteOffset, value, littleEndian) |

每个方法都期望第一个参数是要检索或写入的字节偏移量。请记住，根据数据类型，数据可能需要多个字节来存储。无符号 8 位整数需要一个字节来存储，而 32 位浮点数需要四个字节。使用 DataView 时，你需要自行管理这一点，确保确切知道数据需要多少字节并使用正确的方法。例如：

```
var buffer = new ArrayBuffer(20),
view = new DataView(buffer),
value;
view.setUint16(0, 25);
```

