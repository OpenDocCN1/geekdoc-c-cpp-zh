

```csharp
this.label1.TabIndex = 0;
this.label1.Text = "ID";
// 
// label2
// 
this.label2.AutoSize = true;
this.label2.Location = new System.Drawing.Point(26, 46);
this.label2.Name = "label2";
this.label2.Size = new System.Drawing.Size(52, 13);
this.label2.TabIndex = 1;
this.label2.Text = "Password:";
// textBoxID
// 
this.textBoxID.Location = new System.Drawing.Point(85, 20);
this.textBoxID.Name = "textBoxID";
this.textBoxID.Size = new System.Drawing.Size(195, 20);
this.textBoxID.TabIndex = 2;
// textBoxPassword
// 
this.textBoxPassword.Location = new System.Drawing.Point(85, 46);
this.textBoxPassword.Name = "textBoxPassword";
this.textBoxPassword.Size = new System.Drawing.Size(195, 20);
this.textBoxPassword.TabIndex = 3;
// 
// buttonCancel
// 
this.buttonCancel.DialogResult = System.Windows.Forms.DialogResult.Cancel;
this.buttonCancel.Location = new System.Drawing.Point(205, 72);
this.buttonCancel.Name = "buttonCancel";
this.buttonCancel.Size = new System.Drawing.Size(75, 23);
this.buttonCancel.TabIndex = 4;
this.buttonCancel.Text = "Cancel";
// buttonOk
// 
this.buttonOk.Location = new System.Drawing.Point(124, 72);
this.buttonOk.Name = "buttonOk";
this.buttonOk.Size = new System.Drawing.Size(75, 23);
this.buttonOk.TabIndex = 5;
this.buttonOk.Text = "OK";
// Login
//
this.AcceptButton = this.buttonOk;
this.AutoScaleDimensions = new System.Drawing.SizeF(6F, 13F);
this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
this.CancelButton = this.buttonCancel;
this.ClientSize = new System.Drawing.Size(292, 109);
this.Controls.Add(this.buttonOk);
this.Controls.Add(this.buttonCancel);
this.Controls.Add(this.textBoxPassword);
this.Controls.Add(this.textBoxID);
this.Controls.Add(this.label2);
this.Controls.Add(this.label1);
this.FormBorderStyle = System.Windows.Forms.FormBorderStyle.FixedSingle;
this.MaximizeBox = false;
this.MinimizeBox = false;
this.Name = "Login";
this.ShowInTaskbar = false;
this.SizeGripStyle = System.Windows.Forms.SizeGripStyle.Hide;
this.Text = "Login";
this.ResumeLayout(false);
this.PerformLayout();

}

#endregion

private System.Windows.Forms.Label label1;
private System.Windows.Forms.Label label2;
private System.Windows.Forms.TextBox textBoxID;
private System.Windows.Forms.TextBox textBoxPassword;
private System.Windows.Forms.Button buttonCancel;
private System.Windows.Forms.Button buttonOk;

}
```

## 创建 Windows Presentation Foundation 项目

Windows Presentation Foundation (WPF) 项目的行为与 WinForms 项目非常相似。事实上，WPF 设计器和编辑器的设计目标之一，就是以习惯于 Windows Forms 开发的开发人员感到熟悉的方式运行。就像我们之前对 WinForms 项目所做的那样，我们通过从“文件” > “新建项目”对话框中选择模板（WPF 应用程序）来启动开发和设计过程。

项目中会自动创建两个 XAML 文件：MainWindow.xaml（表示应用的主窗口）和 App.xaml（Visual Basic 中为 Application.xaml，表示应用本身）。这些文件类似于新建 Windows Forms 项目时创建的 Form1.cs/Form1.vb 和 Program.cs/Module1.vb 文件。

使用 WPF 项目时，你首先注意到的区别是，默认情况下会显示两个不同的窗格。在一个窗格中，你可以看到窗口的设计图面；在另一个窗格中，你可以看到包含窗体 XAML 声明的编辑器。这种设计视图实际上与 Web 应用程序使用的相同（我们将在下一个主题中探讨）。有关在 IDE 中加载的 Window1.xaml 文件的视图，请参见图 6.41。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_290_0.png)

图 6.41 WPF 设计器中的初始窗口。

这些窗格中的每一个只是同一窗口的不同视图：可视视图和文本/XAML 视图。例如，我可以通过从“工具箱”将按钮拖动到设计图面上，或者直接将 XAML 声明键入 XAML 窗格中，将按钮添加到窗口，如下所示：

单击此处查看代码图像

```
<Button Height="25" Name="button1"
Width="75">Button</Button>
```

设计视图和 XAML 视图会自动保持同步。

由于 WPF 基于矢量图形，你可以使用设计器左下角的组合框控件在设计器中放大和缩小。请注意，你可以按住 Ctrl 键并使用鼠标滚轮直接控制缩放级别。图 6.42 显示了带有按钮的 Window1 内容，放大了 10 倍。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_291_0.png)

图 6.42 WPF 设计器中的十倍放大。

## 使用分割窗格

你可以控制设计窗格和 XAML 窗格在 IDE 中的显示和位置。有一个带有双向箭头的小按钮，按下后会交换两个窗格的位置。你也可以单击“水平分割”或“垂直分割”按钮，将窗格从水平方向更改为垂直方向（或反之）。最后，你可以单击“折叠/展开窗格”按钮来折叠任一窗格。

位于设计窗格和 XAML 编辑器窗格边界上的一组控件用于控制缩放、窗格管理/排列和其他功能（参见图 6.43）。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_292_0.png)

图 6.43 WPF 编辑器控件。

## 添加控件

WPF 窗口通过与 Windows 窗体和 Web 窗体开发中使用的相同的“工具箱”拖放操作来填充控件。控件定位和大小调整通过吸附线、网格线和大小框来辅助，这些元素与 WinForms 版本略有不同，但执行相同的任务（参见图 6.44）。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_293_0.png)

图 6.44 在 WPF 设计器中定位控件。

我们将在第 21 章“构建 WPF 应用程序”中更详细地介绍 WPF 开发。

## 开发 Web 窗体

Web 窗体代表 Web 应用程序的用户界面元素。传统上，在 .NET 中，Web 窗体一词特指在服务器上动态处理的页面（使用 ASP.NET）。在此，我们采用更广泛的定义，使用该术语来指代任何可以在 Visual Studio IDE 中开发和设计的 Web 页面，无论是静态还是动态。

HTML 设计器（也称为 Web 设计器）是 Windows 窗体和 WPF 设计器的姊妹应用程序；它允许你以可视方式设计和编辑 Web 页面的标记。与两个客户端应用程序设计器一样，它与 HTML 设计器和源视图协同工作，以涵盖 Web 页面设计所需的所有方面。我们将在第 V 部分“构建 Web 应用程序”中深入介绍整个 Web 应用程序开发过程；以下部分介绍 Web 设计器和编辑器的基础知识。

## 设计 Web 窗体应用程序

Web 页面设计始于 Web 项目。如前所述，使用 Visual Studio 构建 Web 页面或网站有两种不同的方法。这两种方法各自由唯一的项目模板表示。具体来说，我们讨论的是“Web 应用程序”与“网站”项目。在第 4 章“解决方案和项目”中，我们涉及了这两种项目类型之间的一些核心差异；第 17 章“使用 ASP.NET 5 构建现代网站”中有更多细节等待你了解。但是，由于使用 Web 设计器构建 Web 页面的实际过程在两种项目类型之间保持相同，我们在此专注于通过演练网站项目来说明我们的观点。

选择“文件” > “新建网站”，并在对话框中选择“ASP.NET Web 窗体网站”选项。设置源代码目录和源语言后，单击“确定”，让 Visual Studio 创建项目及其初始 Web 页面。

Web 设计器与 WPF 设计器外观相似；它有一个充当画布的设计图面，允许从“工具箱”放置和定位对象。虽然它们与我们在 WPF 设计器中看到的窗格控件略有不同，但具有相同的基本功能。你可以在“分割”模式下工作，其中设计器和标记编辑器在单独的窗格中可见，或者你可以选择仅打开设计器或编辑器中的一个来工作。

现在来看看当你尝试模仿之前使用 Windows 窗体构建的登录窗体时会发生什么。（实际上，这里有一个预构建的登录窗体组件可供你使用；但是，为了演示开发过程，我们将先凑合拼凑一个简单的登录窗体，以供比较。）

## 添加和排列控件

添加和排列控件的过程与 Windows 窗体或 WPF 设计器的过程不变。只需将控件从“工具箱”拖动到设计器图面上即可。在此示例中，你需要两个标签、两个文本框和一个“确定”按钮（因为这不是对话框，你可以省略“取消”按钮）。更改控件属性的方式相同，通过“属性”窗口进行处理。你可以选择标签和命令按钮，并以这种方式设置它们的文本。

**注意** 向 Web 页面添加控件时，请注意默认布局模式是相对的。也就是说，控件不是放置在屏幕上的绝对坐标处，而是相互之间相对放置。绝对定位通过样式表来实现。例如，你可以选择一个标签控件，编辑其样式属性，并将位置模式选择为“绝对定位”。这样，你就可以使用控件在窗体上自由移动了。

默认情况下提供一个格式工具栏；它提供用于常见文本的按钮

