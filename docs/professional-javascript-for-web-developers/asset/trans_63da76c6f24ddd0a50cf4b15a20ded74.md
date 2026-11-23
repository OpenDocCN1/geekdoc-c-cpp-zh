

选项对象是这样传入的：

```
var drawing = document.getElementById('drawing');
//make sure <canvas> is completely supported
if (drawing.getContext){
    var gl = drawing.getContext("experimental-webgl", { alpha: false});
    if (gl){
        //proceed with WebGL
    }
}
```

WebGLExample01.htm

大多数上下文选项用于高级用途。在许多情况下，默认值将满足您的需求。

如果无法通过getContext()创建WebGL上下文，某些浏览器可能会抛出错误。出于这个原因，最好将调用包装在try-catch块中：

```
var drawing = document.getElementById('drawing'),
gl;
//make sure <canvas> is completely supported
if (drawing.getContext){
    try {
        gl = drawing.getContext("experimental-webgl");
    } catch (ex) {
        //noop
    }
}
if (gl){
    //proceed with WebGL
} else {
    alert("WebGL context could not be created.");
}
```

WebGLExample01.htm

## 常量

如果您熟悉OpenGL，那么您也熟悉用于操作的大量常量。这些常量在OpenGL中带有gl_前缀命名。在WebGL中，每个常量都可在WebGL上下文对象上使用，不带gl_前缀。例如，GL_COLOR_BUFFER_BIT常量可作为gl.COLOR_BUFFER_BIT使用。WebGL以这种方式支持大多数OpenGL常量（某些常量不可用）。

## 方法命名

OpenGL中的许多方法名称，因此WebGL中的方法名称也倾向于包含有关将与该方法一起使用的数据类型的信息。如果方法可以接受不同类型和数量的参数，则会添加后缀以指示预期输入。该方法将指示参数的数量（1到4），后跟数据类型（“f”表示float，“i”表示int）。例如，gl.uniform4f()期望传入四个浮点数，gl.uniform3i()期望传入三个整数。

许多方法还允许传入数组，而不是单独的参数。这由字母“v”表示，它是vector的缩写。因此，gl.uniform3iv()接受包含三个值的整数数组。在讨论WebGL的过程中，请牢记此约定。

## 准备绘制

使用WebGL上下文时的第一步之一是用纯色清除<canvas>以准备绘制。为此，您首先必须通过clearColor()方法分配要使用的颜色。该方法接受四个参数：红色、绿色、蓝色和alpha。每个参数必须是0到1之间的数字，定义作为最终颜色一部分的值强度。请参阅以下示例：

```
gl.clearColor(0, 0, 0, 1); //black
gl.clear(gl.COLOR_BUFFER_BIT);
```

![](img/aa3758c8bb399783ef1ddf650540c2c3_619_0.png)

WebGLExample01.htm

此代码将清除颜色缓冲区值设置为黑色，然后调用clear()方法，它相当于OpenGL中的glClear()。提供参数gl.COLOR_BUFFER_BIT告诉WebGL使用先前定义的颜色填充区域。通常，所有绘制操作都以调用清除绘制区域开始。

## 视口和坐标

开始时，定义WebGL视口是个好主意。默认情况下，视口设置为使用整个<canvas>区域。要更改视口，请调用viewport()方法并传入相对于<canvas>元素的x、y、宽度和高度。例如，此调用使用整个<canvas>元素：

```
gl.viewport(0, 0, drawing_width, drawing_height);
```

视口使用与网页中通常使用的不同的坐标系统定义。x和y坐标从<canvas>元素左下角的(0,0)开始，向上和向右增加，可以定义为点(width–1, height–1)（参见图15-15）。

![](img/aa3758c8bb399783ef1ddf650540c2c3_619_1.png)

(0,0) 图15-15

了解视口的定义方式后，您可以仅使用<canvas>元素的一部分进行绘制。请参阅以下示例：

```
//viewport is a quarter of the <canvas> in the lower-left corner
gl.viewport(0, 0, drawing.width/2, drawing.height/2);

//viewport is a quarter of the <canvas> in the upper-left corner
gl.viewport(0, drawing.height/2, drawing.width/2, drawing.height/2);

//viewport is a quarter of the <canvas> in the lower right corner
gl.viewport(drawing.width/2, 0, drawing.width/2, drawing.height/2);
```

视口内的坐标系统与定义视口的坐标系统不同。在视口内，坐标从视口中心的点(0,0)开始。左下角是(-1,-1)，右上角是(1,1)（参见图15-16）。

![](img/aa3758c8bb399783ef1ddf650540c2c3_620_0.png)

如果在绘制操作中使用视口外的坐标，则绘制将沿视口裁剪。例如，尝试绘制顶点在(1,2)的形状将导致形状在视口右侧被截断。

## 缓冲区

顶点信息存储在JavaScript的类型化数组中，必须转换为WebGL缓冲区才能使用。缓冲区通过调用gl.createBuffer()创建，然后使用gl.bindBuffer()绑定到WebGL上下文。发生这种情况后，您可以用数据填充缓冲区。例如：

```
var buffer = gl.createBuffer();
gl.bindBuffer(gl.ARRAY_BUFFER, buffer);
gl.bufferData(gl.ARRAY_BUFFER, new Float32Array([0, 0.5, 1]), gl.STATIC_DRAW);
```

调用gl.bindBuffer()将buffer设置为上下文的当前缓冲区。从那时起，所有缓冲区操作都直接在buffer上执行。因此，调用gl.bufferData()不包含对buffer的直接引用，但仍然对其起作用。最后一行使用Float32Array中的信息初始化buffer（您通常会对所有顶点信息使用Float32Array）。如果您打算使用drawElements()输出缓冲区内容，也可以使用gl.ELEMENT_ARRAY_BUFFER。

gl.bufferData()的最后一个参数指示缓冲区将如何使用。这是以下常量之一：

- gl.STATIC_DRAW — 数据将加载一次并用于多次绘制。
- gl.STREAM_DRAW — 数据将加载一次并仅用于少数几次绘制。
- gl.DYNAMIC_DRAW — 数据将被反复修改并用于多次绘制。

除非您是经验丰富的OpenGL程序员，否则大多数缓冲区您可能会使用gl.STATIC_DRAW。

缓冲区将保留在内存中，直到包含页面被卸载。如果您不再需要缓冲区，则最好通过调用gl.deleteBuffer()释放其内存：

```
gl.deleteBuffer(buffer);
```

## 错误

大多数JavaScript和WebGL之间的一个区别是，WebGL操作通常不会抛出错误。相反，您必须在调用可能失败的方法后调用gl.getError()方法。该方法返回一个常量值，指示发生的错误类型。常量如下：

- `gl.NO_ERROR` — 上一次操作期间没有发生错误（值为0）。
- `gl.INVALID_ENUM` — 向期望WebGL常量之一的方法传递了错误的参数。
- `gl.INVALID_VALUE` — 在仅接受无符号数的地方传递了负数。
- `gl.INVALID_OPERATION` — 当前状态无法完成该操作。
- `gl.OUT_OF_MEMORY` — 没有足够的内存来完成该操作。
- `gl.CONTEXT_LOST_WEBGL` — 由于外部事件（例如设备断电），WebGL上下文丢失。

每次调用gl.getError()都返回一个错误值。初始调用后，下一次调用gl.getError()可能会返回另一个错误值。如果有多个错误，则此过程将持续进行，直到gl.getError()返回gl.NO_ERROR。如果您执行了多个操作，则可能希望在循环中调用gl.getError()，例如：

```
var errorCode = gl.getError();
while(errorCode) {
    console.log("Error occurred: " + errorCode);
    errorCode = gl.getError();
}
```

如果您的WebGL脚本未产生正确输出，则在脚本中添加几次gl.getError()调用可能有助于调试问题。

## 着色器

着色器是OpenGL中的另一个概念。WebGL中有两种着色器：顶点着色器和片元着色器。顶点着色器用于将3D顶点转换为要渲染的2D点。片元着色器用于计算绘制单个像素的正确颜色。WebGL着色器独特且具有挑战性的方面在于，它们不是用JavaScript编写的。着色器使用OpenGL着色语言(GLSL)编写，这是一种与C或JavaScript完全不同的独立语言。

