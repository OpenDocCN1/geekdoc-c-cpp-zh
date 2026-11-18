

```html
</script>
</head>
<body>
<h2>Media Capture - Camera</h2>
<input type="file" accept="image/*;capture=camera"
       capture="camera"
       onchange="handleCapture(this.files)"></input>
<div id="thumbnails"></div>
</body>
</html>
```

当页面在浏览器中加载时，会提供正常的“选择文件”提示，如图 15.1 所示。

当用户点击“选择文件”时，浏览器通过 accept 和 capture 属性被告知启动相机选择器，在此情况下会启动 Android 拍照界面，如图 15.2 所示。

拍照完成后，图片文件会发送到页面，并以文件作为参数调用 handleCapture 函数。在 handleCapture 函数中，你首先检查文件以验证其是否为图片类型，然后创建一个新的图片元素，将其添加到页面并使用该文件加载。在图 15.3 中，“选择文件”按钮已被点击几次，拍摄得到的图片已作为缩略图添加到 div 中以供查看。

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_431_0.png)

## 媒体捕获 - 相机

选择文件 未选择文件

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_431_1.png)

图 15.1 清单 15.2 的示例输出，显示页面已准备好捕获图像

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_432_0.png)

图 15.2 设备为拍摄图像而调出默认相机界面。

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_432_1.png)

图 15.3 图像拍摄后，用户会自动返回到 Web 应用，并显示缩略图。

## 设备方向和运动事件

设备方向和运动事件最初是 Device API 工作组中的一个规范，但后来被移至地理位置工作组，因此你不会在当前的 Device API 工作组列表中看到它。我们将其保留为本章的一部分，因为它专注于与用户当前可能使用的设备的内部陀螺仪集成。许多手机、平板电脑甚至计算机都在硬件中内置了这种内部陀螺仪，Chrome 等浏览器代理已将这些事件实现到其 JavaScript 引擎中。

W3C 组织的设备方向规范指定了三个新事件，如下所示：

- deviceorientation：以 alpha、beta、gamma 格式提供方向，显示设备的空间定位
- compassneedscalibration：浏览器代理触发的事件，指示设备的罗盘需要校准
- devicemotion：提供加速度、包含重力的加速度、旋转速率以及用于设备移动的间隔

设备方向中的所有三个事件都在 window 对象上触发，并像 window 对象上的任何普通事件一样注册。deviceorientation 事件通过传递给处理程序的事件数据提供四个可读取的属性：alpha、beta、gamma 和 absolute。alpha、beta 和 gamma 属性对应设备的方向，例如设备的倾斜或旋转。alpha 属性表示旋转，而 beta 和 gamma 分别对应左右倾斜和前后倾斜。例如，放在桌上的笔记本电脑的 beta 为 0，gamma 为 0，而 alpha 将有一个表示其方向的值。对于笔记本电脑，方向基于键盘而非屏幕，而移动电话的方向则是手机本身。absolute 属性表示浏览器是否能为方向角提供绝对值。如果设备无法绝对设置该值，则该值将为 false。在我们的大多数测试中，该值确实为 false，尽管 beta 和 gamma 角度是绝对的，并且在页面执行时 alpha 被设置为任意的 0。

compassneedscalibration 事件是一个简单的事件，用于通知 window 设备的内部罗盘需要校准。根据规范，该事件可能会被网站或应用程序取消，默认的设备校准用户界面可能会被 Web 应用程序提供的自定义校准所取代。但是，有关此事件的详细信息仍待确定。

devicemotion 事件是一个更复杂的事件，因为它包含加速度、旋转和间隔的属性。acceleration 属性是一个实例

| 属性 | 类型 | 描述 |
|---|---|---|
| acceleration | DeviceAcceleration | 设备的加速度，表示为 X、Y、Z 值。 |
| accelerationIncludingGravity | DeviceAcceleration | 包含重力影响的设备加速度，表示为 X、Y、Z 值。 |
| rotationRate | DeviceRotationRate | 通过 alpha、beta 和 gamma 角度显示的设备旋转。 |
| interval | double | 收集加速度和旋转数据的间隔（以毫秒为单位）。预计这是一个常量。 |

的是新接口 DeviceAcceleration 的一个实例，它以 double 数据类型格式提供加速度属性 x、y、z，以显示 X、Y、Z 方向加速度。旋转速率也是一个接口实例，但属于 DeviceRotationRate，它以 alpha、beta、gamma 格式提供旋转。devicemotion 事件的所有属性在规范中都显示为可选属性。表 15.4 更详细地显示了 devicemotion 事件的属性。

## 中级配方：创建气泡水平仪

如果你有机会在移动设备编程领域实践，那么很可能已经在大多数移动平台上见过显示设备方向的气泡水平仪示例原生应用。可以使用 deviceorientation 事件在客户端 JavaScript 中提供相同类型的功能，方法是查看 beta 和 gamma 事件字段。（不需要 alpha 字段，因为气泡水平仪不使用设备的旋转。）在这个配方中，你将使用分层的 canvas 元素创建一个简单的气泡水平仪，构建一个复合气泡水平仪并显示 beta 和 gamma 值，如图 15.4 所示。

你可以改进定位算法以添加诸如将气泡限制在圆内之类的功能，但这个配方将展示处理设备方向数据的基础知识。要创建这个气泡水平仪，请使用清单 15.3 并执行以下步骤：

- 1. 创建一个空白 HTML 页面，包含构成气泡水平仪的三个 canvas 元素，并添加用于显示 beta 和 gamma 值的 span。
- 2. 添加用于设置 canvas 元素样式的 style 部分。

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_435_0.png)

图 15.4 示例输出，显示在倾斜的笔记本电脑上气泡水平仪 canvas 层和 beta/gamma 值

- 3. 添加 init 函数，其中包含在 script 标签中定义的 deviceorientation 事件处理程序。
- 4. 在页面加载时使用 window.addEventListener 启动 init 函数。

> **注意**
>
> 此配方要求你的浏览器支持 canvas 元素，并且你启动此页面的设备具有用于提供 beta 和 gamma 值的内部陀螺仪。

## 清单 15.3 创建带有 Beta 和 Gamma 值的气泡水平仪

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8" />
<title>15.3 Bubble Level</title>
<style>
#canvas {
    height:100px;
    width:100px;
}
</style>
<script>
// canvas and context reference variables for drawing
var cvsBackground;
var ctxBackground;
var cvsBubble;
var ctxBubble;
var cvsCircle;
var ctxCircle;

// Variable holders for the beta and gamma values
var tempBeta = 0;
var tempGamma = 0;

// The canvas location and center variables
var canvasX;
var canvasY;
var canvasXCenter;
var canvasYCenter;

// Initialize the canvas object references and orientation event handler
function init() {
    // Grab references to the canvas objects and their contexts
    cvsBackground = document.getElementById('background');
    ctxBackground = cvsBackground.getContext('2d');
    cvsBubble = document.getElementById('bubble');
    ctxBubble = cvsBubble.getContext('2d');
    cvsCircle = document.getElementById('circle');
    ctxCircle = cvsCircle.getContext('2d');

    // Set the canvas coordinates and center coordinates
    canvasX = parseInt(cvsBackground.offsetLeft);
    canvasY = parseInt(cvsBackground.offsetTop);
    canvasXCenter = parseInt(cvsBackground.width/2);
    canvasYCenter = parseInt(cvsBackground.height/2);

    // Draw the bubble level background
    ctxBackground.fillStyle='#C00';
    ctxBackground.beginPath();
    ctxBackground.arc(canvasXCenter,canvasYCenter,50,0,Math.PI*2,true);
    ctxBackground.closePath();
    ctxBackground.fill();

    // Draw the bubble
    ctxBubble.fillStyle='#0FF';
    ctxBubble.beginPath();
    ctxBubble.arc(canvasXCenter,canvasYCenter,10,0,Math.PI*2,true);
    ctxBubble.closePath();
    ctxBubble.fill();

    // Draw the center circle to designate level
    ctxCircle.strokeStyle='#FFF';
    ctxCircle.lineWidth='5';
    ctxCircle.beginPath();
    ctxCircle.arc(canvasXCenter,canvasYCenter,20,0,Math.PI*2,true);
    ctxCircle.closePath();
    ctxCircle.stroke();
}
</script>
```

