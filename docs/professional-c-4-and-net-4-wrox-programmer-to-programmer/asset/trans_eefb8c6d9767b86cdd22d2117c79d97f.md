

```xml
<Window.Resources>
    <DrawingImage x:Key="StopImage">
        <DrawingImage.Drawing>
            <DrawingGroup>
                <DrawingGroup.Children>
                    <GeometryDrawing>
                        <GeometryDrawing.Pen>
                            <Pen Thickness="5" Brush="OrangeRed" />
                        </GeometryDrawing.Pen>
                        <GeometryDrawing.Geometry>
                            <GeometryGroup>
                                <LineGeometry StartPoint="0, 0" EndPoint="20, 20" />
                                <LineGeometry StartPoint="0, 20" EndPoint="20, 0" />
                            </GeometryGroup>
                        </GeometryDrawing.Geometry>
                    </GeometryDrawing>
                </DrawingGroup.Children>
            </DrawingGroup>
        </DrawingImage.Drawing>
    </DrawingImage>
    <DrawingImage x:Key="StartImage">
        <DrawingImage.Drawing>
            <DrawingGroup>
                <DrawingGroup.Children>
                    <GeometryDrawing Brush="LightGreen">
                        <GeometryDrawing.Geometry>
                            <EllipseGeometry RadiusX="20" RadiusY="20" Center="20,20" />
                        </GeometryDrawing.Geometry>
                    </GeometryDrawing>
                </DrawingGroup.Children>
            </DrawingGroup>
        </DrawingImage.Drawing>
    </DrawingImage>
</Window.Resources>
```

在代码隐藏中，特殊“我的视频”文件夹中的所有视频都分配给了 Window 对象的 DataContext，因此，由于 ComboBox 进行数据绑定，会在 ComboBox 中列出。在 OnPlay() 和 OnStop() 事件处理程序中，会调用 MediaElement 的 Play() 和 Stop() 方法。为了向任务栏项提供视觉反馈，以及在播放和停止视频时，会访问图像资源并将其分配给 TaskbarItemInfo 元素的 Overlay 属性。

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Text;
using System.Windows;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Imaging;
using System.Windows.Shell;

namespace Wrox.ProCSharp.Windows7
{
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
            string videos = Environment.GetFolderPath(
                Environment.SpecialFolder.MyVideos);
            this.DataContext = Directory.EnumerateFiles(videos);
        }

        private void OnPlay(object sender, ExecutedRoutedEventArgs e)
        {
            object image = TryFindResource("StartImage");
            if (image is ImageSource)
            {
                taskBarItem.Overlay = image as ImageSource;
                player.Play();
            }
        }

        private void OnStop(object sender, ExecutedRoutedEventArgs e)
        {
            object image = TryFindResource("StopImage");
            if (image is ImageSource)
            {
                taskBarItem.Overlay = image as ImageSource;
                player.Stop();
            }
        }
    }
}
```

代码片段 TaskbarDemo/MainWindow.xaml.cs

现在可以运行应用程序，从任务栏启动和停止视频，并查看视觉反馈，如图 A-14 所示。

自定义跳转列表是通过向应用程序类添加 JumpList 来完成的。这可以通过在代码中调用静态方法 JumpList.SetJumpList() 来完成，也可以通过将 JumpList 元素作为 Application 元素的子元素添加来完成。

示例代码在代码隐藏中创建跳转列表。JumpList.SetJumpList() 的第一个参数要求是应用程序对象，该对象从 Application.Current 属性返回。第二个参数要求是 JumpList 类型的对象。JumpList 是通过将 JumpList 元素和两个布尔值传递给 JumpList 构造函数来创建的。

![](img/70ec1e507fa16a933b9a183760a019c9_1475_0.png)

## 图 A-14

默认情况下，跳转列表包含常用和最近项目。通过设置 JumpList，可以影响此默认行为。可以添加到 JumpList 的项目派生自基类 JumpItem。可用的类有 JumpPath 和 JumpTask。使用 JumpTask，可以定义当用户从跳转列表中选择此项时应启动的程序。JumpTask 定义了启动应用程序并向用户提供信息所需的属性，即 CustomCategory、Title、Description、ApplicationPath、IconResourcePath、IconResourceIndex 和 Arguments。当用户单击任务栏上的某项时，将使用 readme.txt 文档启动并初始化 JumpList。使用 JumpPath 项，可以定义应列在跳转列表中的文件，以便从该文件启动应用程序。JumpPath 定义了一个 Path 属性用于分配文件名。使用 JumpPath 项要求文件扩展名已与应用程序注册。否则，该项的注册将被拒绝。要查找项目被拒绝的原因，可以向 JumpListRejected 事件注册处理程序。在此，可以获取被拒绝项目的列表 (RejectedItems) 及其原因 (RejectedReasons)。

```csharp
var jumpItems = new List<JumpTask>();
var workingDirectory = Environment.CurrentDirectory;
var windowsDirectory = Environment.GetFolderPath(SpecialFolder.Windows);
var notepadPath = System.IO.Path.Combine(windowsDirectory, "Notepad.exe");
jumpItems.Add(new JumpTask()
{
    CustomCategory = "Read Me",
    Title = "Read Me",
    Description = "Open read me in Notepad.",
    ApplicationPath = notepadPath,
    IconResourcePath = notepadPath,
    WorkingDirectory = workingDirectory,
    Arguments = "Readme.txt"
});
var jumpList = new JumpList(jumpItems, true, true);
jumpList.JumpItemsRejected += (sender, e) =>
{
    var sb = new StringBuilder();
    for (int i = 0; i < e.RejectedItems.Count; i++)
    {
        if (e.RejectedItems[i] is JumpPath)
            sb.Append((e.RejectedItems[i] as JumpPath).Path);
        if (e.RejectedItems[i] is JumpTask)
            sb.Append((e.RejectedItems[i] as JumpTask).ApplicationPath);
        sb.AppendLine(e.RejectionReasons[i]);
    }
};
MessageBox.Show(sb.ToString());
JumpList.SetJumpList(Application.Current, jumpList);
```

运行应用程序并单击鼠标右键时，将看到跳转列表，如图 A-15 所示。

![](img/70ec1e507fa16a933b9a183760a019c9_1476_0.png)

## 图 A-15

要从 Windows 窗体应用程序使用任务栏和跳转列表，可以使用 Windows API Code Pack 中定义的扩展。

## 摘要

在本附录中，您了解了 Windows 7 和 Windows Server 2008 R2 中可用的各种对应用程序开发很重要的功能。

多年来，Microsoft 已定义了指南，指出非管理员应用程序不应需要管理员权限。由于许多应用程序未能遵守该要求，操作系统现在对 UAC 非常严格。用户必须显式地将管理员权限提升到应用程序。您了解了这如何影响应用程序。

本附录介绍了在 Windows Vista 中引入的若干用于更好用户交互的对话框。这些包括替换消息框的新任务对话框，以及按钮控件的命令链接扩展。Windows 7 中的新功能是任务栏项和跳转列表。

仅自 Windows Vista 和 Windows Server 2008 起可用的更多功能在其他章节中介绍：

- 第 19 章，“仪表”，讨论事件日志设施，Windows 事件跟踪 (ETW)。
- 第 21 章，“安全”，介绍了下一代密码学 (CNG)、Crypto API 的相关信息。
- 第 23 章，“System.Transactions”，介绍了基于文件和基于注册表的事务。
- 第 43 章，“Windows Communication Foundation”，使用 Windows 激活服务 (WAS) 托管 WCF 服务。

### 符号

- \\ , 35
- ^ , 35
- | , 35
- \0 , 35
- \a , 35
- \b , 35
- \f , 35
- \n , 35
- \r , 35
- \t , 35
- \v , 35
- \\\\ , 35
- [ . ] 参见花括号
- := . 参见比较运算符
- ; . 参见分号
- ' . 参见单引号
- " . 参见双引号
- &
- 地址运算符，152, 319
- 按位 AND，152, 157, 172, 319, 336
- *
- 转义序列（正则表达式），221
- 间接运算符，152, 319
- +
- 乘法，157, 167, 168, 319
- 加法运算符，151, 164, 165
- 转义序列（正则表达式），221
- 间接运算符，152, 319
- ( ) . 参见强制转换运算符，152, 172
- ( 正则表达式转义序列，221
- : .（命名空间别名限定符），47, 152
- : . % 除法运算符，151, 152, 153, 157
- [ 按位 OR]，152, 157, 172, 319, 336
- /~ .（多行注释），25, 53
- ?
- 转义序列（正则表达式），221
- 运算符，123
- ?:（条件三元）运算符，152, 154, 157, 223, 224
- ??（空合并运算符），123, 152, 156–157
- ->（指针成员访问运算符），323–324
- # .（预处理器指令），53–58, 387
- $（正则表达式转义序列），221
- ^（正则表达式转义序列），221
- //（单行注释），25, 53
- //（XML 文档），53
- [] 索引运算符，152, 172
- @ 符号
- 标识符和，59
- 字符串文本和，37, 220
- 逐字字符串和，219

### A

- abstract（修饰符），100
- abstract 类，93
- abstract 函数，93
- AccelerationRatio，102
- AcceptAllChanges()，873
- AcceptChanges()，837, 838
- AcceptSocket()，672, 679
- 访问控制项 (ACE)，559, 805
- 访问控制列表。参见 ACLs
- 访问修饰符，用于属性，73
- Accessibility，1162
- AccessKey 属性，1130–1131
- Account 类，124, 125
- Account 属性 (ServiceProcessInstaller 类)，681
- Accumulate()，125, 126, 965, 966
- AccumulateSingle()，124, 125
- ACE (访问控制项)，559, 805
- ACID（原子性、一致性、隔离性、持久性），607, 635
- 确认消息，1361
- 确认队列，1376–1377
- ACLs (访问控制列表)，558–561, 568
- 添加，805–806
- COM 互操作和，805–806
- 酌情，802
- 字典，599
- 编程，568
- 读取
- 从目录，803–804
- 从文件，802–803
- 系统，599

