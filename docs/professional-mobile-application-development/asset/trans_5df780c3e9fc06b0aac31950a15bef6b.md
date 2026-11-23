

或

```
var testNS = {
 name: "Namespace Test",
 hello: function(){
 return 'Hello from ' + testNS.name;
 }
};
```

使用 JavaScript 开发 Titanium 时，你可以向窗口添加一个按钮元素，并将按钮标题设置为 "Click Me"。下一步是添加事件监听器以捕获点击事件。最后，将按钮添加到主窗口并显示该窗口。这是 Titanium 中的标准做法。我建议为应用程序中想要包含的每个窗口创建单独的文件，并创建一个用于存放所有 UI 元素声明的包含文件。这样做可以将窗口类本身留给事件处理函数和其他每页处理函数。

```
Titanium.UI.setBackgroundColor('#000');
var mainWindow = Ti.UI.createWindow({
 title: 'Roster',
 backgroundColor:'#fff'
});

var btnHello = Titanium.UI.createButton({
 title: 'Click Me'
});

btnHello.addEventListener('click',function(e)
{
 Titanium.API.info('Button was clicked');
 alert('Hello World!');
});

mainWindow.add(btnHello);
mainWindow.show();
```

## 创建用户界面

Titanium.include() 是在应用程序中包含视图的主要方式。它与 HTML 页面中的 script 标签本质上没有区别，Titanium.include() 允许将资源分配集中在一个位置，从而实现关注点分离。本章后面将展示此示例。

## Titanium 中的基本 UI 元素

本节中提到的所有元素均在 Titanium API 文档中专门列出。我已逐一介绍过每个元素，以便你在开始开发前对它们感到熟悉。

- Activity Indicator: 此元素是设备状态栏中显示的平台特定活动指示器。
- Button: 这是标准按钮元素。
- DashboardItem: 这是一个非常特定的元素，在 DashboardView 类型的 UI 视图中呈现。它实际上是一张图片，在 DashboardView 中可以在 UI 周围移动，并且可以带有徽章覆盖层（类似于 iOS 中的邮件图标）。
- ImageView: 这是标准图像元素。
- Label: 这是标签的标准 UI 元素。（视图中显示的不可编辑文本。）
- ProgressBar: 大家最喜欢讨厌的元素，这是一个高度可自定义的 UI 元素，用于显示相对完成度指标。
- SearchBar: 这是 Titanium 公开的操作系统特定搜索栏。它将搜索按钮和文本字段合并为一个 UI 元素。它拥有管理点击、更改和失焦事件的所有主要事件处理程序。
- Slider: 当处理音量、不透明度或任何需要精细控制的内容时，这为用户提供了粒度选择。
- Switch: 由开/关滑块表示，在 iOS 和 Android 上分别表示复选框开/关，这是用于表示布尔状态的 UI 元素。
- TextArea, TextField: 这些是标准可编辑文本对象。多行使用 TextArea，单行使用 TextField。

## Titanium 中的基本 UI 视图元素

以下元素是用于 Titanium 应用程序内部的视图和容器类型。

- AlertDialog: 这是通过 alert( 'message' ) 调用创建的模态窗口。你也可以通过使用 createAlertDialog 函数来引用它。
- ScrollView: ScrollView 是窗口中你希望可以滚动的一个部分。它的限制在于一次只能沿一个轴滚动。
- ScrollableView: ScrollableView 是一个容器，用于容纳一个或多个可水平滚动的视图。这是你用来表示页面翻转的控件。它还具有内置的分页控件，可用于显示活动页面索引。
- View: 这是一个基本容器。它在窗口上呈现，并容纳你的所有 UI 对象。
- WebView: 这是一个呈现有效 Web 内容的视图。它允许你打开本地或远程内容。它不仅限于 HTML；它还可以打开 PDF 和 SVG。
- Window: 这是最高级别的容器。这是用于表示应用程序中每个单独窗格的内容。
- CoverFlowView: 此视图为与其关联的图像创建幻灯片样式视图。它默认提供水平滚动操作，让你可以循环浏览图像。
- DashboardView: 此视图以类似 iOS 主屏幕的网格呈现 DashboardItem 对象。
- OptionDialog: 此视图向用户呈现一个带有可选选项集的模态框。
- EmailDialog: 此视图呈现一个包含操作系统特定发送电子邮件布局的模态框。

## Titanium 中的基本 UI 数据/布局元素

本节介绍专门用于数据集以及在应用程序内组织视图的布局元素。

- ButtonBar, TabbedBar, Toolbar: 这些元素用于表示可在多个窗格中使用的选项。ButtonBar 元素的呈现方式类似于大多数 iOS 应用程序底部的选项栏。ButtonBar 与 TabbedBar 之间的区别在于 TabbedBar 会以可视方式保持其状态。
- Picker, PickerColumn, PickerRow: 此元素及其子元素用于创建选项选择器 UI 元素。默认情况下，它每行仅呈现一条数据，但通过在每个选择器行中指定选择器列，你可以提供多个不同的选择器。PickerColumn 是选择器元素的子元素 PickerRow 中的项目。
- Tab, TabGroup: TabGroup 是选项卡的容器，而选项卡包含窗口。使用 TabGroup（处于活动状态时）时，它是 UI 的主容器。
- TableView, TableViewRow, TableViewSection: TableView 是用于保存表格数据的标准 UI 元素。TableViewRow 是其子元素，TableViewSection 允许你为行组创建标题。
- 2DMatrix, 3DMatrix: 这些对象保存仿射变换矩阵的值。它们分别用于在二维和三维空间中旋转、缩放和平移（在 3-D 中还包括倾斜）对象。

## 调试

Titanium.API 模块提供了许多用于记录事件的选项：

- Ti.API.debug(): 将你希望视为调试笔记的消息传递到控制台。
- Ti.API.error(): 将错误状态的消息传递到控制台。
- Ti.API.info(): 将成功或非调试消息传递到控制台。
- Ti.API.log(): 将自定义严重程度问题的消息传递到控制台。
- Ti.API.warn(): 当出现非错误问题时，将消息传递到控制台。

Titanium Studio 从 Titanium Mobile SDK 1.7 开始默认捆绑提供。它是一个包含 Titanium 原始开发者包中的构建工具的 IDE，并且还拥有一个非常强大的调试器。设置断点并点击绿色的 bug 图标，在你选择的模拟器中进行调试。另外，在调试模式下运行时，Titanium 会在未捕获的异常或解析错误时中断。错误消息通常足以让你朝正确的方向前进，但有时可能需要多次查看才能明白它们的含义。

## 将 Titanium 连接到市场

在部署到各自的应用市场之前，你需要拥有 Apple 和 Android 的开发者帐户。Apple 开发者帐户的注册在第 7 章中有说明，Google Play 开发者帐户的注册在第 6 章中有介绍。

在如图 10-10 所示的“项目资源管理器”窗口中，右键单击要部署的项目，然后选择相应的部署操作。

要将构建分发到 iTunes App Store，你需要创建一个发布构建。与开发构建一样，Titanium Studio 界面中为你提供了一个选项（参见图 10-11）。

此表单的前四个选项在第 7 章中有概述。接下来，你必须选择要对最终构建进行编译的 SDK 版本。之后，它会要求你提供分发证书；该证书存储在你的密钥链中。最后一个选项询问构建后你希望将编译文件存储在何处。

图 10-11 显示了“分发 — App Store”选项。

![](img/a2ee65fa12dec630c30eee1873b57f84_324_0.png)

图 10-10：部署菜单

要将构建分发到 Google Play，你需要创建一个发布构建。与开发构建一样，Titanium Studio 界面中为你提供了一个选项（参见图 10-12）。你的分发位置是你希望保存构建的文件夹。密钥库位置是保存密钥库文件的文件系统位置。密钥库密码是你创建密钥库时设置的密码。

这与 iOS 流程不同，因为你还必须对应用程序进行签名。将根据你的密码生成一个证书，并且它将与你用于该应用程序的 App ID 绑定。在市场发布后更改此应用程序的 App ID 将阻止应用程序更新或维护。

为你的应用程序获取密钥需要 Java KeyTool 程序（随 Android SDK 分发）；使用说明可在 http://developer.android.com/guide/publishing/app-signing.html#cert 上查看。

![](img/a2ee65fa12dec630c30eee1873b57f84_324_1.png)

图 10-11：设置 iTunes 部署

