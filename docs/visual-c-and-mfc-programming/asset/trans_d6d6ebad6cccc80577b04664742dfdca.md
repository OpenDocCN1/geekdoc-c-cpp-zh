

彩色边框：
您可以使用黑色、灰色或白色来绘制控件的边框。
设计时，将 Type 指定为 Frame，并使用 Color 组合框相应地设置颜色。这些特性分别设置为 SS_BLACKFRAME、SS_GRAYFRAME 和 SS_WHITEFRAME。

![](img/8d750926e7c1e0d6ded8725292a4384d_454_0.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_454_1.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_454_2.png)

控件将填充为黑色、灰色或白色。这些特性分别基于 SS_BLACKRECT、SS_GRAYRECT 和 SS_WHITERECT 值。设计时，将 Type 组合框设置为 Rectangle，并在 Color 组合框中选择其中一种颜色。

![](img/8d750926e7c1e0d6ded8725292a4384d_454_3.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_454_4.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_454_5.png)

静态控件也可用于显示位图。为此，在设计时，将 Type 设置为 Bitmap，并在 Image 组合框中选择一个位图。这些属性通过 SS_ICON 或 SS_BITMAP 控制。

![](img/8d750926e7c1e0d6ded8725292a4384d_454_6.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_454_7.png)

如果要操作静态控件的属性，应将其标识符从 IDC_STATIC 更改为更有意义的名称。

### 实践学习：使用静态控件

- 1. 打开 Geometry 应用程序。如果您没有它，请打开随本书附带的 Geometry3 应用程序
- 2. 在主菜单上，单击 Insert -> Resource 或 Project -> Add Resource...
- 7. 在 Add Resource 对话框中，单击 Import 按钮。
- 8. 找到存放本书练习的文件夹，并在 Look in 组合框中显示其 Pictures 文件夹
- 9. 单击 Geome3D，然后单击 Open
- 10. 在 Resource View 中，使用 Properties 窗口，将位图的 ID 更改为 IDB_GEOME3D
- 11. 显示 IDD_G3D 对话框
- 在 Controls 工具栏上，单击 Picture 按钮，然后单击对话框左上角区域
- 12. 在 Properties 窗口中，将 Type 更改为 Bitmap
- 13. 单击 Image 组合框的箭头并选择 IDB_GEOME3D
- 14. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_455_0.png)

- 15. 关闭对话框并返回到 MSVC

## 15.1.3 图片控件

如果需要为应用程序显示图片，Visual C++ 提供了一个专门用于此目的的控件。为此，您可以使用可从 Insert ActiveX Control 获得的 Microsoft Picture Clip Control。将其添加到应用程序后，使用其 Picture 属性页来指定要显示的图片。

### 实践学习：显示图片

> 注意
> 由于 MSVC 7 处理位图的方式，以下项目在 MSVC 7 中可能无法按预期工作

- 1. 创建一个名为 PictClip 的新基于对话框的应用程序，并将对话框标题设置为 Picture Clip Display
- 2. 删除 TODO 行、OK 按钮和 Cancel 按钮
- 3. 在对话框的任意位置右键单击，然后单击 Insert ActiveX Control...
- 4. 在 Insert ActiveX Control 对话框中，向下滚动并单击 Microsoft Picture Clip Control。(版本 6)：

![](img/8d750926e7c1e0d6ded8725292a4384d_456_0.png)

- 5. 单击 OK
- 6. 如果您使用的是 MSVC 6，请显示 Properties 窗口并单击 Picture 属性页。单击 Browse... 按钮。如果您使用的是 MSVC 7，在 Properties 窗口中，单击 Picture 字段。然后单击省略号按钮 [...]
- 7. 找到包含本书练习的文件夹，并在 Look In 组合框中显示其 Pictures 文件夹
- 8. 单击 GoodDay，然后单击 Open
- 9. 根据需要调整对话框大小并测试应用程序：

![](img/8d750926e7c1e0d6ded8725292a4384d_457_0.png)

- 10. 关闭对话框并返回到 MSVC

## 15.2 动画控件

### 15.2.1 概述

动画是一系列组合在一起的图片，用于生成视频片段。它可以用于向用户显示正在进行的任务的进展。这使得此类任务不那么枯燥。例如，复制一张 CD 通常是一个耗时数分钟的长过程。为了让用户知道何时正在执行此类任务，您可以显示一个动画。

Microsoft Windows 提供了一些可用于应用程序的小型动画。这些动画（如同 Visual Studio 或 Visual C++ 的许多其他资源一样）默认未安装。在设置过程中，如有需要，可以安装它们。如果您忘记安装它们且需要它们，请再次运行 Setup 并选择 Add/Remove 按钮。然后单击 Options 检查列表框中的复选框。如果您只想要视频或某些资源，请单击 Graphics 项，然后单击 Change Options，并选择所需的项目。随后，您可以单击 Continue 来安装视频。

如果您需要除提供的动画之外的其他动画，可能需要自行创建。Visual C++ 不是用于创建动画的地方。您可能需要图形软件来完成此操作。

要使用常规动画，视频必须是标准的 Microsoft Windows 音频/视频格式：Audio Video Interleaved 或 AVI。因此，它必须是带有 .avi 扩展名的文件。如果文件同时包含音频和视频，则只会考虑视频部分。

### 实践学习：动画简介

- 1. 创建一个名为 Video1 的新基于对话框的项目
- 2. 删除 TODO 行和 OK 按钮
- 3. 将 Cancel 按钮的标题更改为 &Close

### 15.2.2 动画控件和属性

动画首先源自由外部应用程序创建的 avi 文件。因此，您的应用程序中必须已有要播放的视频。要为应用程序提供动画，在设计时，从 Controls 工具箱中单击 Animate 按钮 [H]，然后单击主机上的所需区域。

要在对话框或窗体上表示动画帧，控件会绘制一个矩形。通常，动画将在该区域内播放。创建动画的人在制作视频时可能没有使用相同的矩形尺寸。因此，当要求播放时，动画的左上角将设置为与您的矩形左上角对应。如果您希望动画在分配的矩形中居中，请将控件的 Center 属性设置为 True。这等同于添加 ACS_CENTER 样式。在此情况下，视频的中心将与矩形的中心匹配，尽管动画可能仍不完全匹配矩形的尺寸。

播放视频时，您可以选择显示视频的原始背景颜色或透视效果。创建视频时，其作者可以使用透明度来允许查看主机的颜色。在此情况下，要在视频播放时显示主机的颜色，请将 Transparent 属性设置为 True。如果您以编程方式创建控件，请添加 ACS_TRANSPARENT 样式。

如果您希望视频在其主机（对话框或窗体）出现后立即开始显示，请将其 Auto Play 属性设置为 True。如果您正在动态创建控件并希望其视频在父级出现时立即播放，请添加 ACS_AUTOPLAY 样式。

### 实践学习：制作视频动画

- 1. 从 Controls 工具箱中单击 Animation 按钮 [H]，并在对话框左上角区域到右中部之间绘制一个矩形

![](img/8d750926e7c1e0d6ded8725292a4384d_458_0.png)

- 2. 使用 Properties 窗口，将 Border 值设置为 False 或取消选中它
- 3. 将 Auto Play、Center 和 Transparent 值设置为 True 或选中它们

- 4. 为 Animator 控件添加一个 (Control) 变量并将其命名为 m_Animator

### 15.2.3 动画方法

Animator 控件基于 CAnimatorCtrl 类。因此，如果您想以编程方式创建动画，必须首先声明 CAnimatorCtrl 类型的变量或指向它的指针。您可以在视图或对话框类中执行此操作。声明变量或指针后，要初始化对象，请调用其 Create() 方法。示例如下：

```
class CControlsDlg : public CDialog
{
// Construction
public:
CControlsDlg(CWnd* pParent = NULL); // standard constructor
~CControlsDlg();
...
private:
CAnimatorCtrl *Player;
};
CControlsDlg::CControlsDlg(CWnd* pParent /*=NULL*/)
: CDialog(CControlsDlg::IDD, pParent)
{
//{{AFX_DATA_INIT(CControlsDlg)
// NOTE: the ClassWizard will add member initialization here
//}}AFX_DATA_INIT
Player = new CAnimatorCtrl;
}
CControlsDlg::~CControlsDlg()
{
delete Player;
}
...
BOOL CControlsDlg::OnInitDialog()
{
CDialog::OnInitDialog();
// TODO: Add extra initialization here
RECT Recto = { 5, 5, 360, 360 };
Player->Create(WS_CHILD | WS_VISIBLE |
ACS_TRANSPARENT | ACS_AUTOPLAY,
Recto, this, 0x1884);
return TRUE; // return TRUE unless you set the focus to a control
// EXCEPTION: OCX Property Pages should return FALSE
}
```

创建控件后，必须提供一个要播放的视频。这是通过使用 CAnimatorCtrl::Open() 方法打开视频文件来完成的。它有两个重载版本，如下所示：

