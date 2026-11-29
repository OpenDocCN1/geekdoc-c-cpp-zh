

```
</ProjectSubType>
<SortOrder>1000</SortOrder>
<CreateNewFolder>true</CreateNewFolder>
<DefaultName>Basic Console</DefaultName>
<ProvideDefaultName>true</ProvideDefaultName>
<LocationField>Enabled</LocationField>
<EnableLocationBrowseButton>true</EnableLocationBrowseButton>
<Icon>__TemplateIcon.ico</Icon>
</TemplateData>
<TemplateContent>
<Project TargetFileName="ConsoleBase.csproj" ReplaceParameters="true">
<ProjectItem ReplaceParameters="true">
TargetFileName="ConsoleProcessor.cs">CommandProcessor.cs
</ProjectItem>
<ProjectItem ReplaceParameters="true">
TargetFileName="CommandProcessorItem.cs">CommandProcessorItem.cs
</ProjectItem>
<ProjectItem ReplaceParameters="true" TargetFileName="Program.cs">
OpenInEditor="true">Program.cs
</ProjectItem>
<Folder Name="Properties" TargetFolderName="Properties">
<ProjectItem ReplaceParameters="true" TargetFileName="AssemblyInfo.cs">
AssemblyInfo.cs
</ProjectItem>
</Folder>
</Project>
</TemplateContent>
<WizardExtension>
<Assembly>SimpleWizard, Version=1.0.0.0, Culture=Neutral,
PublicKeyToken=641eb7314f7120d3
</Assembly>
<FullClassName>SimpleCommentWizard.CommentWizard</FullClassName>
</WizardExtension>
</VSTemplate>
```

可以看到，在 `<TemplateData>` 部分只有微小的修改——现在名称以 `wizard` 结尾。真正的变化是插入了包含两个子元素的 `<WizardExtension>` 部分：

- <Assembly>— 此处指定实现向导逻辑的类所在的程序集名称。此处应指定可在 GAC 中解析的程序集名称。使用将程序集插入 GAC 时所用的名称。如果只是简单复制，列表中的名称会导致向导无法工作，因为它可能具有不同的公钥标记。

- <FullClassName>— 此处指定模板中使用的实现向导逻辑的类的全名。该类必须是程序集的一部分并实现 `IWizard` 接口。如你所料，一个程序集可以包含不止一个向导类。

如果你按照本节中的步骤操作，并将修改后的 Basic Command Console.zip 复制到用户项目模板文件夹，那么所有拼图碎片现在都已就位。启动 Visual Studio 2010，选择“文件”+“新建”+“项目”。在 Visual C# 根类别中，你将找到 Basic Command Console Wizard。创建项目时，将显示向导，如图 4-19 所示。选择“AS IS”选项，然后单击“确定”。

项目生成后，Program.cs 文件将打开，你可以看到所选的标题注释：

```
// ========================================================================
// The application is provided as it is.
// ========================================================================
using System;
using System.Linq;
using System.Reflection;
using System.ComponentModel;

namespace Basic_Command_Console1
{
    class Program
    {
        // ...
    }
}
```

现在你已准备好了解模板部署的相关内容。

## 部署模板

虽然仅为自己创建模板很有用，但当模板被团队或大型社区重复使用时，其价值会显著增长。

Visual Studio 2008 发布几个月后，Microsoft 推出了 Visual Studio Gallery（http://www.visualstudiogallery.com）。这是一个面向 Visual Studio 相关产品和扩展的新门户，包括免费和付费的附件，如自定义控件、工具和实用程序、模板、入门工具包等等。在很短的时间内，Visual Studio Gallery 成为 Visual Studio 社区成员的中心场所。截至撰写本文时，库中约有 1,400 个组件可用，其中超过 300 个可免费使用！

随着 Visual Studio 2010 的发布，此库的价值显著增长。新 IDE 具有一个名为 Extension Manager 的新功能，可用于直接从 Visual Studio Gallery 下载和安装工具、控件和模板。此外，“新建项目”和“添加新项目”对话框也进行了扩展，可用于浏览上传到库中的模板。当你找到想要使用的在线模板——或者只是想试用——时，可以立即开始使用它。

在接下来的讨论中，你将了解在决定导出模板并使其可供团队甚至开发者社区形成的生态系统使用时，可以选择的选项。

## 导出和导入模板

到目前为止，在本章中，你已创建了几个项目和项模板，包括一个简单的向导。在这些练习中，你已多次导出和导入模板。大部分情况下，你使用了导出模板向导，但也手动将模板集成到了 Visual Studio 中。

### 手动导出

表示项目模板或项模板的 .zip 文件可以手动创建和导出。你可以通过将 .zip 存档解压到工作文件夹来从现有模板开始，也可以从头开始创建。以下是一些帮助你手动创建模板的提示：

- 将要包含在模板中的所有文件复制到工作文件夹，保持文件夹层次结构。如果你尚未准备好用于替换的占位符，可以现在进行准备。

- 创建模板清单文件。确保在 `<TemplateData>` 部分中使用正确的信息，并在 `<TemplateContent>` 部分中使用正确的文件名和路径。不要忘记，所有路径都应相对于表示 .zip 存档的工作文件夹。

- 为模板创建图标和预览图像文件。你可以省略它们，但在这种情况下，IDE 将为你的模板使用默认图标且没有预览图像。

- 压缩文件时，不要将父文件夹放入 .zip 存档中！当 Visual Studio 扫描文件夹查找模板时，它会找到你的 .zip 文件，但不会将其识别为模板定义，因为存档根目录中没有直接包含清单文件。

### 使用导出模板向导

本章前面你已使用过导出模板向导，因此应该对它有扎实的了解。如你所见，该向导有四个页面：

- 选择模板类型（图 4-12）

- 选择要导出的项（图 4-13）

- 选择项引用（图 4-14）

- 选择模板选项（图 4-15）

创建项目模板时，向导仅显示第一页（选择模板类型）和最后一页（选择模板选项）；而对于项模板，所有页面都允许你指定模板数据。你可以直观地使用向导，因为它提供了足够的帮助来指示应填写哪些字段和选项。但是，最后一页（选择模板选项）需要一些解释。

图 4-20 显示了填充了提示的“选择模板选项”页面，这些提示可帮助你了解特定模板信息将显示在何处。

![](img/82380937858cf194794c233587bd3c1e_153_0.png)

图 4-20：选择模板选项向导页面

“预览图像”字段在 Visual Studio 2010 中是全新的。它允许你为模板分配一张图像（甚至可以比模板图标更大），在“新建项目”和“添加新项目”对话框中选择模板时，此项将显示在右侧窗格中。此图标还可在 Visual Studio Gallery 中用作共享扩展的预览图像。图 4-21 显示了模板预览图像的显示示例：

![](img/82380937858cf194794c233587bd3c1e_154_0.png)

图 4-21：模板的预览图像

图 4-20（选择模板选项页面）还会显示模板将导出到的输出位置及其完整文件名。你可以使用此字段复制文件名以供日后使用。

此页面上有两个有用的复选框，提供几个关键选项：

- 你可以告知向导，除了导出模板外，还打算立即将其导入 Visual Studio。

- 你可以要求向导显示输出文件夹。

导出的模板将复制到“我的文档”文件夹下的 Visual Studio 10\My Exported Templates 目录。但是，当你选择自动导入选项时，模板文件还将根据其类型复制到 Visual Studio 10\Templates\ProjectTemplates 或 Visual Studio 10\Templates\ItemTemplates 文件夹。

## 部署模板文件

与此同时，你的模板包含一个简单的 .zip 文件。如果要部署更多模板，可以一起处理它们的 .zip 存档。当你实现一个或多个自定义模板向导时，必须将表示它们的程序集移动到 GAC，或移动到 Visual Studio 用于程序集解析的位置。

