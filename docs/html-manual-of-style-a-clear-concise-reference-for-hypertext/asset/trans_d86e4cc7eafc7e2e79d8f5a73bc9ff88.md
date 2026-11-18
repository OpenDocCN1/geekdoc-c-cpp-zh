

```html
value="other"/>Other</label>
</p>
<!-- checkboxes -->
<p>I'm interested in: <br/>
<label><input type="checkbox" name="aches"/>Aches</label><br/>
<label><input type="checkbox" name="cakes"/>Cakes</label><br/>
<label><input type="checkbox" name="fakes"/>Fakes</label><br/>
<label><input type="checkbox" name="lakes"/>Lakes</label><br/>
<label><input type="checkbox" name="rakes"/>Rakes</label><br/>
</p>
```

```html
<!-- textarea for comments -->
<textarea name="comment" rows="6" cols="50" onfocus="this.value='';">
Use this space for comments
</textarea>
</fieldset>
```

```html
<!-- submit and reset buttons -->
<p align="right">
<input type="submit" value="Join"/>
<input type="reset" value="clear"/>
</p>
</form>
</body>
</html>
```

向 textarea 元素添加了一小段 JavaScript，当用户通过鼠标点击或手指轻触使其获得焦点时，会清除初始消息：

`onfocus="this.value='';"`

图 2.26 展示了使用示例 2.26 创建的表单在典型浏览器中的显示效果。不幸的是，与本章中的其他示例不同，你无法离线测试此表单的工作方式。你需要一个 Web 服务器和表单到电子邮件的 CGI 脚本。在 Web 上搜索“formmail.cgi”以查找可以上传到服务器的副本（如果服务器上尚未存在）。请务必阅读 README 文件中的说明，了解如何防止脚本被垃圾邮件发送者使用。

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_118_0.png)

图 2.26：带有输入文本字段、单选按钮和复选框的输入表单

select 元素提供了一种创建单选和多选输入的方法。与单选按钮和复选框一样，用户面前呈现了一组预定义的选项。但是，select 元素在网页上显示为单个、紧凑的表单控件。select 元素是一个容器，一个或多个 option 元素是其唯一允许的子元素。例如，示例 2.26 中的“性别”问题可以作为带有以下代码的 select 元素来呈现：

```html
<p>Gender:
<select name="sex">
    <option value="male">Male</option>
    <option value="female">Female</option>
    <option value="other">Other</option>
</select></p>
```

要允许用户从菜单中选择多个选项，请向 select 元素添加 multiple 属性。例如，作为示例 2.26 中复选框的替代方案，可以使用以下代码：

```html
<p>I'm interested in:
<select name="Interests" multiple>
<option value="aches">Aches</option>
<option value="cakes">Cakes</option>
<option value="fakes">Fakes</option>
<option value="lakes">Lakes</option>
<option value="rakes">Rakes</option>
</select></p>
```

图 2.26a 展示了典型浏览器如何显示两个示例 select 元素。请注意添加 multiple 属性带来的巨大差异。如果没有该属性，select 元素会创建一个下拉菜单，当用户单击控件时激活该菜单。激活的菜单位于其他页面元素之上并与其重叠。由于这些差异，Web 开发人员经常使用 HTML 表格来布局表单的各个元素。这是 HTML 表格仅应用于标记表格信息这一规则的可接受例外。但是，使用表格时，请记住，表单元素可以位于表格单元格（th、td）元素内，但整个表格元素可以位于表单内，而表单不能打破表格。例如，表单元素不能是表格主体（tbody）或表格行（tr）元素的直接子元素。

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_119_0.png)

图 2.26a：单选和多选 select 元素

使用 multiple 属性时，select 元素会创建一个与其嵌入文本对齐的打开式菜单。select 元素的定位方式是使其最后一项的基线与周围文本的基线对齐。通过使用各种替代点击方式（这些方式特定于设备和操作系统），用户可以选择无、一个或多个选项。

还有一个重要的区别。没有 multiple 属性的 select 元素始终返回一个值，默认情况下为第一个选项项。如果用户在提交表单时未选择任何选项，带有 multiple 属性的 select 元素不会返回值。要覆盖此行为，可以向任何 option 元素添加 selected 属性。例如：

```html
<option value="quakes" selected>Quakes</option>
```

## HTML5 画布

canvas 元素是 HTML5 最令人兴奋的新增功能之一。正如其名称所暗示的那样，canvas 元素在网页上创建一个矩形绘图表面，其高度和宽度由 height 和 width 属性的值给出。canvas 元素是一个块级元素。其内容是为不支持 canvas 元素的浏览器和其他用户代理提供的回退内容。回退内容不应包含其他块级元素，但可以包含图像和其他内联标记。

```html
<canvas id="c1" width="360" height="360">
Sadly, your browser doesn't support the <em>canvas</em> element.
</canvas>
```

画布上发生的事情由脚本控制。画布应用程序编程接口（API）提供了几十种方法或函数，用于绘制线条、弧和矩形；用图案和颜色填充区域；编写样式文本；操作图像和视频；以及其他有趣的活动。涵盖所有这些内容本身就需要一本书；但我们可以看一个快速示例来了解画布的工作原理。示例 2.27 有一个 400×400 像素的 canvas 元素，用户可以通过单击各种按钮在其上绘制不同颜色的较小正方形。

## 示例 2.27：使用 canvas 元素的 HTML 代码

```html
<!DOCTYPE html>
<html>
<head>
<title>Example 2.27</title>
</head>
<body style="text-align: center; margin: 1in;">

<canvas id="square" width="400" height="400"
   style="border: thin solid">
   Sadly, your browser does not support the <em>canvas</em> element.
</canvas>

<div>
<button onclick="draw('red')">red</button>
<button onclick="draw('orange')">orange</button>
<button onclick="draw('yellow')">yellow</button>
<button onclick="draw('green')">green</button>
<button onclick="draw('aqua')">aqua</button>
<button onclick="draw('blue')">blue</button>
<button onclick="draw('violet')">violet</button>
</div>

<script type="text/javascript">
/* Get the canvas element and establish a drawing context */
var canvas = document.getElementById("square");
var square = canvas.getContext("2d");
var offset = 0; var sqsize = 400;

/* function to draw a filled square */
function draw(color) {
   square.fillStyle = color;
   square.fillRect(offset, offset, sqsize, sqsize);
   if (sqsize > 40) { offset += 20; sqsize -= 40; }
}
</script>
</body>
</html>
```

示例 2.27 中定义的 canvas 元素一开始是空白的。它周围有一个浅边框，只是为了让我们在本示例中看到它的位置。在进行任何绘制之前，没有要求以可视方式显示 canvas 元素。画布下方的每个按钮在单击时都会调用 draw 函数，并将关联的颜色名称作为参数传递给该函数。draw 函数绘制一个填充了参数提供的颜色的 400×400 像素矩形。每次响应用户的按钮单击绘制一个彩色正方形时，下一个正方形的原点会向下和向右移动 20 像素，正方形的大小会减小 40 像素。

图 2.27 展示了示例 2.27 的代码在 HTML5 浏览器中的显示效果，此时所有七个按钮已按从左到右的顺序单击完毕。

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_122_0.png)

图 2.27：带有交互式画布的网页

## 摘要

以下是本章需要记住的重要要点：

- HTML 代码由标记元素、注释和字符实体组成。
- 标记元素为用户代理理解页面内容提供语义信息。CSS 提供样式化和呈现内容的指令。
- 文档对象模型（DOM）在 HTML 页面元素及其内容与可由 JavaScript 和其他语言编写的客户端脚本操作的数据对象之间提供映射。
- 标记元素可以具有属性。属性会更改元素的外观或行为，而不会更改元素内容的语义含义。
- HTML 标记元素有两种类型——块级元素（会更改内容流）和内联元素（不会更改内容流）。块级元素可以浮动，以便其他内容围绕它换行。
- 当锚元素和 area 元素带有 URL 值的 href 属性时，会创建超链接。超链接可以具有相对、根或完整地址。
- 内联图像就像大块文本。除非浮动，否则它们与相邻内容对齐并参与内容流。
- HTML5 为音频和视频内容添加了原生支持。audio 和 video 元素为旧浏览器提供回退到其他媒体支持方法的机制。
- 新的 HTML5 canvas 元素为 Web 开发人员提供了一个交互式绘图区域，其中图像数据可以使用 JavaScript 进行操作。

