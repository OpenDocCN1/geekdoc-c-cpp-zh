
对于 Hello World 应用，您无需在此屏幕上执行任何操作。

## 创建用户界面

本应用的用户界面相当简单。它包含一个标签和一个按钮。我们不会对任何 UI 元素进行花哨的设计，但欢迎您探索并扩展应用程序，以体验您的第一个 iOS 应用。

### 视图中的控件

从项目导航器中选择 MainStoryboard.storyboard 文件。然后需要在视图上放置一个标签控件。您可以在 IDE 右下角的对象库中找到可用的控件。找到标签控件，并将控件拖动到 storyboard 中。现在您的应用应该看起来与图 7-26 类似。

![](img/a2ee65fa12dec630c30eee1873b57f84_240_0.png)

图 7-26：Hello World Storyboard

当您在 storyboard 中单击标签时，应该在 Xcode 右上角的身份检查器中看到特定于该控件的设置。身份检查器是一个设置工具，可让您控制字体颜色、大小以及您正在使用的控件特定的其他选项。图 7-27 显示了编辑按钮设置时的身份检查器界面。

下一步是向视图添加一个按钮。按钮的添加方式与标签控件相同，即将控件拖动到视图上。在此示例中，将按钮文本设置为 Change Label。

## 连接控件

到此为止，您应该拥有一个包含两个控件的视图：一个标签和一个按钮。如果运行应用程序，您应该在 iOS 模拟器中看到您开发的界面，但您尚未告诉应用程序做任何事情。对于该平台的新开发人员来说，将控件连接到事件可能比较棘手。

您首先要做的是显示助手编辑器。您可以通过选择 IDE 右上角附近的“Tuxedo”按钮来打开或关闭此编辑器，如图 7-28 所示。

取决于您设置助手编辑器显示的位置，您的布局可能与以下屏幕截图不同。要更改助手编辑器在屏幕上的确切显示位置，可以从 Xcode 菜单中选择“视图 ➤ 助手编辑器”，然后选择您希望编辑器显示的位置。

## 定义标签

下一步有点棘手。您需要在头文件中定义控件。为此，按住键盘上的 Control 键，并将标签控件从 storyboard 单击并拖动到助手编辑器中显示的头文件（参见图 7-29）。

![](img/a2ee65fa12dec630c30eee1873b57f84_241_0.png)

图 7-27：Xcode 控件特定设置

![](img/a2ee65fa12dec630c30eee1873b57f84_241_1.png)

图 7-28：切换助手编辑器

![](img/a2ee65fa12dec630c30eee1873b57f84_241_2.png)

图 7-29：定义控件

释放鼠标后，会出现一个对话框要求您命名对象。我们喜欢为控件名称遵循匈牙利命名法，因此请将标签命名为 lblChangeMe，如图 7-30 所示。

![](img/a2ee65fa12dec630c30eee1873b57f84_242_0.png)

## 连接按钮

按钮的事件连接与图 7-31 所示类似。

您最关心的是 Touch Up Inside 事件，即手指从控件上抬起时发生的事件。您希望在此处添加逻辑。为此，只需单击 Touch Up Inside 事件旁边的圆圈，并将其拖动到助手编辑器，如图 7-32 所示。与标签一样，系统会提示您输入名称；将此事件命名为 btnChangeText_click。

![](img/a2ee65fa12dec630c30eee1873b57f84_242_1.png)

![](img/a2ee65fa12dec630c30eee1873b57f84_242_2.png)

## 编写代码

UI 完成并连接后，您现在可以告诉应用在触摸时 Touch 事件应执行什么操作。为此，打开 ViewController.m 文件，并添加以下方法：

```
- (IBAction)btnChangeText_click:(id) sender {
    NSString* newText = @"My new text";
    lblChangeMe.text = newText;
    NSLog(newText);
}
```

此代码定义一个新字符串，将标签文本设置为新字符串，然后将新字符串记录到事件查看器中。如果您正确遵循了步骤，您的应用在 iOS 模拟器中应该看起来与图 7-33 类似，并且您应该在 Xcode 的输出窗口中看到类似图 7-34 的日志文件。

![](img/a2ee65fa12dec630c30eee1873b57f84_243_0.png)

图 7-33：已完成的 Hello World iOS 应用

![](img/a2ee65fa12dec630c30eee1873b57f84_243_1.png)

图 7-34：Hello World 应用的输出

与所有 Hello World 类型的应用一样，其意图是让您了解项目结构以及 UI 与代码之间的基本交互。在此基础上，下一部分将处理更复杂的原生 iOS 应用。

## 在 iOS 中构建 Derby 应用

Derby 应用的理念是在此书中涵盖的所有移动平台上构建相同的应用。iOS 版本与您迄今构建或将在未来章节中构建的其他版本非常相似。

要求是列出 Lansing Derby Vixens 滚球曲棍球队的阵容作为主要功能，然后列出世界上所有滚球曲棍球队，并能够查看他们的团队阵容。

## 用户界面

Derby 应用包含数据列表，因此您在整个应用程序中使用表格视图向用户显示信息。首先在 Xcode 中创建一个新的选项卡式应用程序，如图 7-35 所示。

![](img/a2ee65fa12dec630c30eee1873b57f84_244_0.png)

图 7-35：创建选项卡式应用

默认情况下，Xcode 创建一个包含带有选项卡导航的 Storyboard 的新 iOS 应用程序。您的项目需要包含三个表格视图和一个导航控制器。表格视图用于列出关于 Derby 球队和阵容的数据，而导航控制器使您能够创建一个“后退栈”，以便用户在查看完球队阵容数据后可以返回到球队名称表格视图。首先从对象库中将三个表格视图控制器拖动到 storyboard 上，然后删除默认添加的视图。

删除之前的视图并添加表格视图后，您需要将它们连接到导航控制器。为此，在 Storyboard 中 Control-单击 Tab Bar View 上的 Tab Bar Controller 图标，并将其拖动到新视图，如图 7-36 所示。

![](img/a2ee65fa12dec630c30eee1873b57f84_245_0.png)

图 7-36：将视图连接到选项卡栏

出现提示时，从图 7-37 所示的对话框中选择 Relationship 作为 Storyboard segue 的类型。这会为刚刚链接的表格视图在 Tab Bar Controller 中添加一个新图标。

![](img/a2ee65fa12dec630c30eee1873b57f84_245_1.png)

图 7-37：为 segue 选择关系

为 storyboard 的其余部分设置 segue 非常相似。使用 Control-拖动功能将主 Tab Bar Controller 链接到 Navigation Controller，然后将 Navigation Controller 链接到 League Table View，并将 League Table View 链接到 Details Table View，如图 7-38 所示。

![](img/a2ee65fa12dec630c30eee1873b57f84_245_2.png)

图 7-38：为联赛链接导航控制器

从 Leagues 视图创建的 segue 需要具有“Details”标识符。这使您能够从代码中触发此特定 segue。为此，单击 segue（Leagues Table View 和 Details Table View 之间的箭头），并打开身份检查器。在 Identifier 框中输入 Details，如图 7-39 所示。

![](img/a2ee65fa12dec630c30eee1873b57f84_246_0.png)

图 7-39：为 segue 添加标识符

![](img/a2ee65fa12dec630c30eee1873b57f84_246_1.png)

图 7-40：关系已完成

完成此任务后，您应该拥有一个看起来与图 7-40 类似的 storyboard。要获取完整的代码示例，请访问本书在 http://www.wrox.com 上的页面，然后单击“下载代码”选项卡。

## 团队阵容

有了 storyboard 后，您现在可以编写代码来填充表格视图。从 Team Roster 选项卡开始，它将访问 Web 服务并获取所有 Lansing Derby Vixens 的列表。
