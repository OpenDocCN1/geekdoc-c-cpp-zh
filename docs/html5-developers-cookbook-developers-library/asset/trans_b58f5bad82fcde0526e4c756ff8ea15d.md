

```javascript
// find our max data value to scale the graph
for (var i = 0; i < numBars; i++) {
    if (chartData.bars[i].value > maxValue) {
        maxValue = parseInt(chartData.bars[i].value);
    }
}
```

```javascript
// determine the width of each bar
barWidth = (chartWidth / numBars)-barMargin;
```

```javascript
// initialize animation variables
idxStep = 0;
numSteps = 100;
growSpeed = 6;
}
```

```javascript
function drawAxis() {
    // Set line width for the axis lines
    context.lineWidth = 2;
    // draw y-axis - from lower left to upper left
    context.moveTo(chartMargin+chartAxisSpace, chartHeight+chartMargin);
    context.lineTo(chartMargin+chartAxisSpace, chartMargin);
    context.stroke();
    // draw X axis - from lower left to lower right
    context.moveTo(chartMargin+chartAxisSpace, chartMargin+chartHeight);
    context.lineTo(chartMargin+chartAxisSpace+chartWidth, chartMargin+chartHeight);
    context.stroke();
    // Set the line width back to 1 pixel
    context.lineWidth = 1;
}
```

```javascript
// Add data marks to the y-axis
var markerAmount = parseInt(maxValue / numYLabels);
context.textAlign = "right";
context.fillStyle = "#000";
// Loop through and add the markers to the y-axis
for (var i = 0; i < numYLabels; i++) {
    // Determine the label and X and Y points
    markerLabel = i * markerAmount;
    markerXPos = chartMargin+chartAxisSpace - 5;
    markerYPos = chartMargin + (chartHeight -
        (i*markerAmount*chartHeight/maxValue));
    // Add the text marker at the positions determined
    context.fillText(markerLabel, markerXPos, markerYPos, chartAxisSpace);
}
```

```javascript
// Add labels for each bar based on the chart data
context.textAlign = 'center';
// loop through each bar and add the title
for (var i=0; i<numBars; i++) {
    // determine the X and Y positions for the marker
    markerXPos = chartMargin+chartAxisSpace+ barMargin + (i *
    (barWidth+barMargin)) + (.5*barWidth);
    markerYPos = chartMargin+chartHeight + 10;
}
// Add the text under the bottom of the bar
context.fillText(chartData.bars[i].title, markerXPos, markerYPos, barWidth);
}
```

```javascript
// Add y-axis title
// Save the present context
context.save();
// Move the 0,0 point to the y-axis title point
context.translate(chartMargin+10, chartHeight/2);
// Rotate the current drawing context counter-clockwise 90 degrees
context.rotate(Math.PI*90 / 180);
// Add our text title
context.fillText('Sales (in 000s)',0,0);
// Restore the context drawing orientation
context.restore();
```

```javascript
// Add X Axis Title
context.fillText('Year', chartMargin+chartAxisSpace+(chartWidth/2), chartMargin+chartHeight+40);
```

```javascript
// Animation function to grow the bars vertically
// Called on a timeout based on number of steps
function growBars() {
    // Declare our bar x, y, and h
    // barWidth is predetermined above
    var barStartX = 0;
    var barStartY = 0;
    var barHeight = 0;
    // bar value variable from the data set
    var barValue = 0;
    // Loop through the bars and draw each based on step
    for (var i=0; i < numBars; i++) {
        // get the bar value
        barValue = parseInt(chartData.bars[i].value);

        // calculate the bar height, starting x and y points
        barHeight = barValue * chartHeight / maxValue / numSteps * idxStep;
        barStartX = chartMargin + chartAxisSpace + (i * (barWidth + barMargin)) +
        barMargin;
        barStartY = chartMargin + (chartHeight-barHeight);

        // call the helper function to draw the bar
        drawBar(barStartX, barStartY, barWidth, barHeight);
    }
}

// Grow the bars more if they have not finished growing
if (idxStep<numSteps) {
    idxStep++;
    setTimeout('growBars()',growSpeed);
}
}
```

```javascript
// helper function to draw a bar based on dimensions passed
// could pass in context along with other params to customize
function drawBar(barX, barY, barW, barH) {
    // Create rectangle with fill
    context.fillStyle = '#00c';
    context.fillRect(barX, barY, barW, barH);

    // Add shadow to bar
    context.shadowOffsetX = 3;
    context.shadowOffsetY = 3;
    context.shadowBlur = 3;
    context.shadowColor = 'rgba(200, 200, 200, .3)';

    // Add line border on the bar
    context.strokeStyle = '#000';
    context.lineWidth = 1;
    context.strokeRect(barX, barY, barW, barH);
}
```

```javascript
// on page load initialize the bar chart
window.addEventListener('load',initGraph,false);
```

```html
<script>
</head>
<body>
<h1>Growing Bar Chart</h1>
<canvas id="graph" width="600" height="400">
This browser does not support the canvas element.
</canvas>
</body>
</html>
```

页面加载时，将调用 initGraph 函数，进而调用 initSettings 函数，用于设置图表的所有设置。接下来，initGraph 将调用 drawAxis 方法。drawAxis 函数将为 x 轴和 y 轴绘制两条线。然后，该函数将根据初始化中设置的标记数量向 y 轴添加数据标记。对于 x 轴，您使用 JSON 图表数据中每个柱状图的 title 属性。请注意，您将每个柱状图的文本居中对齐。最后，该函数添加 y 轴标题，该标题逆时针旋转 90 度，以及 x 轴。

接下来，initGraph 函数调用 growBars 函数。growBars 函数是简单动画的核心，它递增动画步骤，以按百分比确定根据 chartData 中的结束柱状图值每个柱状图应增长多少。这样一来，每次执行 growBars 函数时，该函数都会按比例增长每个柱状图。在计算每个柱状图的新尺寸后，growBars 函数将带有柱状图尺寸调用辅助函数 drawBar，以便在画布上实际绘制柱状图。一旦 growBars 函数遍历了图表的所有柱状图，该函数就会检查此步骤是否为动画的最后一步。如果还有更多步骤，则该函数会设置一个超时，在递增步骤索引后再次调用 growBars 函数。图 6.11 展示了柱状图如何通过此动画增长。

要更改柱状图的速度或增长率，只需在 initSettings 函数中更改 numSteps 和 growSpeed 变量即可。

**提示** 使用 HTML5 画布创建动画甚至交互式图表非常简单，如您在上一个示例中所见。如果您想了解使用 HTML5 画布创建图表（从基本折线图到复杂的玫瑰图）的无限可能性，您会希望查看 www.rgraph.net 上的 RGraph JavaScript 和 HTML5 画布图表库。该库的开发者已经完成了繁重的工作，只要您遵守许可协议，如果需要，可以将其集成到您自己的项目中。无论哪种情况，该库都展示了将画布与 JavaScript 结合使用的潜力。

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_191_0.png)

图 6.11 柱状图柱的增长

## 摘要

在本章中，您了解了 Canvas API。Canvas API 在绘图功能方面有大量可提供的内容，远超本文所述内容。然而，掌握这些基础知识后，您现在拥有探索 Canvas API 更高级方法和主题的工具。我们鼓励您挑战其极限，让您的艺术创造力自由流淌。

## 使用 HTML5 嵌入视频

除非您在过去五年左右的时间里与世隔绝，否则我们确信您一定使用过 YouTube 和 Vimeo 等网站，换句话说，就是在页面中嵌入视频的网站。尽管这些网站是视频共享的主要平台，但我们在过去十年左右的时间里一直以某种方式将视频放在线上。问题在于，视频展示没有统一标准，因此我们不得不使用 Flash 等插件，或使用 object 元素来播放 QuickTime 文件。

您可能认为没有问题，因为这些方法大多数时候都能工作。问题是，您不应该依赖第三方插件来传递视频。在 HTML5 中，您现在有了一种新的标准方法，可以在网页中原生呈现视频。您可以使用 video 元素。

在本章中，您将了解 video 元素的基础知识，然后探讨一些编解码器以及，一如既往，一些跨浏览器问题。您还将学习如何使用字幕和说明来提高视频的可访问性，最后，您将使用新的 HTML5 媒体 API 创建自己的视频播放器和控件。

### 初学者配方：使用 video 元素包含视频

要了解使用新 video 元素在页面上放置视频的非常基本的示例，请查看清单 7.1 中的代码。

### 清单 7.1 video 元素的基本用法

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
```

