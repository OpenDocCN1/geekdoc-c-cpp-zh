

- 3. 添加 window.addEventListener 以在页面加载时启动 showGrid 函数，以及 canvas 和 context 变量声明。
- 4. 添加 showGrid 函数以在画布上绘制线条、点和文本。

## 列表 6.2 绘制画布网格

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8" />
<title>6.2 Canvas Grid System</title>
<style>
#canvas {
    border:1px solid #03F;
    background:#CFC;
}
</style>
<script>
// Declare our canvas and context reference variables
var context;

// Lay the Grid on to the canvas
function showGrid() {
    // Get references to the canvas and then the drawing context
    canvas = document.getElementById('canvas');
    context = canvas.getContext('2d');

    // Set line width and color for the grid lines
    context.lineWidth = 1;
    context.strokeStyle = '#999';

    // Set the line spacing for the grid lines
    lineSpacing = 100;

    // Initializing the x and y positions
    var xPos = 0;
    var yPos = 0;

    // Determine the number of horizontal and vertical lines on the grid
    var numHorizontalLines = parseInt(canvas.height/lineSpacing);
    var numVerticalLines = parseInt(canvas.width/lineSpacing);

    // Draw the horizontal lines
    for (var i=1; i<numHorizontalLines;i++) {
        yPos = i*lineSpacing;
        context.moveTo(0,yPos);
        context.lineTo(canvas.width,yPos);
        context.stroke();
    }

    // Draw the vertical lines
    for (var i=1; i<=numVerticalLines;i++) {
        var xPos = i*lineSpacing;
        context.moveTo(xPos,0);
        context.lineTo(xPos,canvas.height);
        context.stroke();
    }

    // Add circles and coordinates to the grid intersections
    for (var y=0; y<=numHorizontalLines; y++) {
        for (var x=0; x<=numVerticalLines; x++) {
            // calculate the x and y position
            xPos = x*lineSpacing;
            yPos = y*lineSpacing;

            // if at (0,0) then change color
            if (x==0 && y==0) {
                context.fillStyle='#f00';
            } else {
                context.fillStyle='#000';
            }

            // draw circle at point
            context.beginPath();
            // Draws a circle of radius 5 at the x and y position
            context.arc(xPos,yPos,5,0,Math.PI*2,true);
            context.closePath();
            context.fill();

            // Display the text for the coordinate
            // Check if on last vertical and place text on left
            if (x==numVerticalLines) {
                context.textAlign = 'right';
                xPos -= 5;
            } else {
                context.textAlign = 'left';
                xPos += 5;
            }

            // Check if on bottom horizontal and place text above
            if (y==numHorizontalLines) {
                yPos -= 8;
            } else {
                yPos += 12;
            }
            // Add the text to the canvas
            context.fillText('(' + xPos+', '+yPos+')', xPos,yPos);
        }
    }
}

// on page load initialize the bar chart
window.addEventListener('load',showGrid,false);
</script>
</head>
<body>
<h1>Canvas Grid System</h1>
<canvas id="canvas" width="600" height="400">
The Canvas HTML element is not supported by your browser.
Please run this page in a different browser.
</canvas>
</body>
</html>
```

这里我们不会对实际的线条、点或文本绘制深入探讨，因为这些形状绘制方法和效果将在本章后面描述。关键在于理解当你想要在画布上绘制时发生的过程。在此示例中，你已在 HTML 中创建了一个画布元素，宽 600 像素，高 400 像素。此外，画布元素已设置了边框和背景色样式。当在浏览器中运行代码时，你将看到此边框和背景色。由于画布默认是透明的，且代码仅在画布上绘制线条、点和文本，因此背景样式颜色会显示出来。

页面加载时，将触发 showGrid 函数。在此示例中，你首先需要做的是获取画布元素的引用，然后获取画布的上下文以用于绘制。获得上下文后，你可以设置一些基本设置，例如使用 context.lineWidth 设置线宽，以及使用 context.strokeStyle 设置要使用的颜色。然后将网格线间距设置为 100，将初始起始坐标设置为 0,0，并确定需要绘制的水平线和垂直线的数量。利用这些信息，代码随后通过每 100 像素向下移动位置并在画布上绘制一条线来绘制所有水平线。完成水平线后，代码从左到右绘制垂直线，每条线从画布顶部绘制到底部。请记住，对于 y 方向，顶部为 0，且向下增加。

绘制完网格线后，你还需要添加交点及其坐标。要绘制点，你将在每个点上使用工具绘制一个圆，该工具将在本章后面详细介绍。在每个点上，你还将使用 fillText 方法显示坐标文本。默认情况下，文本将左对齐且顶部对齐，这对于网格的所有点都可以，但最右列和最底行除外。如果不更改文本对齐方式就显示这些点，则文本将不可见，因为它会在上下文上绘制但超出画布可视区域。相反，代码将确定点是否位于最后一列或底行，并修改该位置的对齐方式。

> 注意
> 由于画布基于像素操作，在二维世界中，在画布上绘制的顺序非常重要。Canvas API 中没有图层的概念，因此你构建绘图的顺序将更好地决定最终产品。例如，如果在绘制带有实色背景的标志之前将标志的文本添加到画布上，那么你的文本将被覆盖。相反，你应该先绘制标志背景，然后在其上绘制文本。

你刚刚绘制了第一个画布图形，同时了解了画布上下文中网格系统的工作原理。现在让我们来看看画布功能的基本绘图形状或方法，以及一些可用的效果。

## 画布工具

画布提供了一组基本工具，如下所示，你可以使用这些工具在画布上创建各种简单和复杂的形状。在此示例中，你将简要了解每个工具，并查看每个工具的一些快速示例。

- 矩形：在特定位置绘制具有特定宽度和高度的矩形
- 线：从点 A 创建一条线到点 B
- 路径：使用一条或多条线或曲线创建路径
- 弧：根据特定尺寸创建弧，也可用于创建圆
- 曲线：创建两种曲线之一：贝塞尔曲线或二次曲线

## 初学者示例：制作简单形状和线条

在此示例中，你将绘制正方形和三角形等简单形状，并学习如何绘制线条和路径。

### 绘制和设置矩形或正方形的样式

使用 fillRect(pos-x, pos-y, width, height)，你可以绘制矩形或正方形：

```
canvas.fillRect(0, 0, 100, 100);
```

这将创建一个 100 像素乘 100 像素的正方形，并将其放置在画布左上角 (0,0) 处，如图 6.2 所示。默认情况下，正方形将是黑色的，这相当无聊，所以让我们来添加一些颜色。

在画布提供的基本工具集之上，有一些可以与工具配合使用的效果：

- 填充：控制形状的填充参数
- 描边：控制形状中使用的线条的描边
- 渐变：允许在形状中使用线性或径向填充模式
- 透明度：定义画布上所有形状的不透明度级别，或通过填充 RGBa 值针对特定形状定义
- 阴影：提供易于使用的阴影，可应用于单个形状
- 合成：遮罩或裁剪画布区域，并控制画布上形状构建的整体顺序

你在本章中已经简要了解过这些效果的一些方法。以下是可用于形状的一些更常见的效果方法：

- strokeStyle：指定形状周围线条的颜色或样式
- fillStyle：指定形状内部使用的颜色或样式
- shadowOffsetX/shadowOffsetY：指定阴影的距离
- shadowBlur：指定模糊效果的级别
- shadowColor：指定阴影的颜色
- createLinearGradient：在形状内部创建线性渐变
- createRadialGradient：在形状内部创建径向渐变

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_165_0.png)

图 6.2 使用画布绘制的正方形

