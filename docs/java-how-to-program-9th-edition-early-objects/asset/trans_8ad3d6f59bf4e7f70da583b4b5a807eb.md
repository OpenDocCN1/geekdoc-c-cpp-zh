

```html
<html>
<body>
<applet code = "welcomeApplet.class" width = "300" height = "45">
</applet>
</body>
</html>
```

图 23.7 | WelcomeApplet.html 将 WelcomeApplet（图 23.6）加载到 applet 容器中。

（< 和 >）。第 2–5 行指定文档的 **body 元素**——这表示将在网页中显示的元素。第 3–4 行指定一个 **applet** 元素，它告诉 applet 容器加载特定的 applet，并定义其在 applet 容器中的显示区域大小（以像素为单位的宽度和高度）。

applet 及其对应的 HTML 文档通常存储在磁盘的同一目录中。通常，浏览器会从连接到 Internet 的计算机（非您自己的计算机）加载 HTML 文档。但是，HTML 文档也可以位于您的计算机上（如第 23.2 节所示）。当 applet 容器在 HTML 文档中遇到 applet 元素时，它会从包含 HTML 文档的同一位置加载 applet 的 .class 文件（或文件）。

applet 元素具有多个 **属性**。第 3 行中的第一个属性 code = "welcomeApplet.class" 表示文件 WelcomeApplet.class 包含已编译的 applet 类。第 3 行中的第二个和第三个属性表示 applet 的 **宽度** (300) 和 **高度** (45)（以像素为单位）。</applet> 标记（第 4 行）终止从第 2 行开始的 applet 元素。</html> 标记（第 6 行）终止 HTML 文档。

> **常见编程错误 23.1**
> 忘记结束 </applet> 标记会阻止 applet 在某些 applet 容器中执行。appletviewer 会在未指示错误的情况下终止。某些 Web 浏览器会简单地忽略不完整的 applet 元素。

> **错误预防提示 23.1**
> 如果在将 applet 加载到 appletviewer 或浏览器时收到 MissingResourceException 错误消息，请仔细检查 HTML 文档中的 <applet> 标记是否存在语法错误，例如属性之间的逗号 (,)。

appletviewer 只理解 <applet> 和 </applet> HTML 标记，并忽略文档中的所有其他标记。appletviewer 是测试 applet 并确保其正确执行的理想位置。一旦验证了 applet 的执行，您可以将其 HTML 标记添加到其他人可以在其 Web 浏览器中查看的网页中。

要在 appletviewer 中执行 WelcomeApplet，请打开命令窗口，切换到包含 applet 和 HTML 文档的目录，然后键入

```
appletviewer WelcomeApplet.html
```

> **错误预防提示 23.2**
> 在 Web 浏览器中执行 applet 之前，请先在 appletviewer 中测试您的 applet。浏览器通常会将 applet 的副本保存在内存中，直到关闭所有浏览器窗口为止。如果您更改了 applet，重新编译它，然后在浏览器中重新加载它，浏览器可能仍会执行 applet 的原始版本。

> **错误预防提示 23.3** 在 applet 将要执行的每个 Web 浏览器中测试您的 applet，以确保其正确运行。

### 23.3.2 在 Web 浏览器中执行 Applet

图 23.6 中的示例程序执行演示了 WelcomeApplet 在 appletviewer 和 Mozilla Firefox Web 浏览器中的执行情况。要在 Firefox 中执行 applet，请执行以下步骤：

- 1. 从“文件”菜单中选择“打开文件...”。
- 2. 在出现的对话框中，定位到包含您要执行的 applet 的 HTML 文档的目录。
- 3. 选择 HTML 文档。
- 4. 单击“打开”按钮。

在其他 Web 浏览器中执行 applet 的步骤类似。在大多数浏览器中，您可以直接键入 <Ctrl>+O 以打开一个对话框，该对话框允许您从本地计算机选择 HTML 文档。

> **错误预防提示 23.4** 如果您的 applet 在 appletviewer 中执行但不在 Web 浏览器中执行，则 Java 可能未针对您的浏览器安装和配置。在这种情况下，请访问网站 java.com 并单击“免费 Java 下载”按钮为您的浏览器安装 Java。

## 23.4 Applet 生命周期方法

既然您已创建了一个 applet，让我们来考虑一下 applet 容器从 applet 加载到浏览器到由浏览器终止期间所调用的五个 applet 方法。这些方法对应于 applet 生命周期的各个方面。图 23.8 列出了这些方法，这些方法从类 JApplet 继承到您的 applet 类中。表格指定了每个方法的调用时间并说明了其用途。除了方法 paint 之外，这些方法默认具有空方法体。如果您希望在 applet 中声明其中任何方法，并让 applet 容器调用它们，则必须使用图 23.8 中显示的方法头。

| 方法 | 描述 |
|---|---|
| `public void init()` | 当 applet 加载以执行时，由 applet 容器调用一次。此方法初始化 applet。在此处执行的典型操作包括初始化字段、创建 GUI 组件、加载要播放的声音、加载要显示的图像（参见第 24 章）以及创建线程（参见第 26 章）。 |
| `public void start()` | 在方法 `init` 执行完成后，由 applet 容器调用。此外，如果用户浏览到另一个网站，然后返回到 applet 的 HTML 页面，则会再次调用方法 `start`。该方法执行首次加载 applet 时必须完成的任务，以及每次重新访问 applet 的 HTML 页面时都必须执行的任务。在此处执行的操作可能包括启动动画或启动其他执行线程。 |
| `public void paint( Graphics g )` | 在方法 `init` 和 `start` 之后，由 applet 容器调用。当 applet 需要重绘时，也会调用方法 `paint`。例如，如果用户用屏幕上的另一个打开窗口遮盖 applet，然后再将其揭开，则会调用 `paint` 方法。在此处执行的典型操作涉及使用 applet 容器传递给 `paint` 方法的 `Graphics` 对象 `g` 进行绘图。 |
| `public void stop()` | 当用户通过浏览到另一个网页而离开 applet 的网页时，由 applet 容器调用此方法。由于用户可能会返回到包含 applet 的网页，因此方法 `stop` 执行可能需要暂停 applet 执行的任务，以便 applet 在未显示在屏幕上时不占用计算机处理时间。在此处执行的典型操作将停止动画和线程的执行。 |
| `public void destroy()` | 当 applet 正在从内存中移除时，由 applet 容器调用此方法。当用户通过关闭所有浏览器窗口退出浏览会话时会发生这种情况，也可能在用户浏览到其他网页时由浏览器酌情发生。该方法执行清理分配给 applet 的资源所需的任何任务。 |

图 23.8 | applet 容器在 applet 执行期间调用的 JApplet 生命周期方法。

> **常见编程错误 23.2**
> 声明与图 23.8 中显示的不同的方法头的方法 `init`、`start`、`paint`、`stop` 或 `destroy` 会导致 applet 容器不会调用这些方法。您在方法版本中指定的代码不会执行。可以将 `@Override` 注释应用于每个方法以防止此问题。

## 23.5 使用方法 init 进行初始化

我们的下一个 applet（图 23.9）计算用户在输入对话框中输入的两个值的和，并通过在 applet 中的矩形内绘制一个 String 来显示结果。和存储在 AdditionApplet 类的实例变量中，因此可以在 `init` 方法和 `paint` 方法中使用。您可以用来将此 applet 加载到 applet 容器（即 appletviewer 或 Web 浏览器）中的 HTML 文档如图 23.10 所示。

