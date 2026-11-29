

| METHOD | DESCRIPTION |
| :--- | :--- |
| ProjectFinishedGenerating | 当项目生成完成时运行向导逻辑。仅当向导属于项目模板时，IDE 才会调用此方法。该方法带有一个 EnvDTE.Project 类型的输入参数，用于描述项目。您可以使用此方法获取有关项目的信息，甚至更改项目结构或属性。此方法是根据从用户处收集的信息向项目添加新文件——或更改现有文件——的良好占位符。 |
| ProjectItemFinishedGenerating | 当项目项生成完成时运行向导逻辑。仅当向导属于项模板时，IDE 才会调用此方法。该方法带有一个 EnvDTE.ProjectItem 类型的输入参数，用于描述生成的项。您可以使用此方法获取有关该项的信息，甚至更改其属性。 |
| RunFinished | 当向导完成所有任务时运行向导逻辑。您可以使用此方法清理向导使用的资源。 |
| RunStarted | 在模板向导运行开始时运行自定义向导逻辑。这是应显示向导用户界面的方法。用户界面可以从用户处收集信息，并相应地构建模板。此方法有四个参数：<br>automationObject — 这是对自动化对象的引用，允许访问表示 IDE 项目和服务的 EnvDTE 实例。<br>replacementsDictionary — 这是一个关联占位符及其替换值的字典。此方法可以用新的键值对扩展此字典。<br>runKind — 这是 WizardRunKind 的一个实例，用于告知向导正在处理的模板类型（项目、项或多项目）。<br>customParams — 这是一个对象数组，表示在模板清单文件的 <WizardData> 部分中定义的键值对。 |
| ShouldAddProjectItem | 指示是否应将指定的项目项添加到项目中。该方法的参数是要添加的文件的完整路径。 |

表 4-7 中显示的方法顺序并不反映它们在模板生成过程中触发的顺序和模式。以下是这些方法被调用的实际顺序：

- 1. 在发生任何其他活动之前，对于任何类型的向导，都会调用 RunStarted 方法，以便您初始化向导逻辑并通过显示的 UI 从用户处收集信息。
- 2. 模板系统使用替换字典（RunStarted 方法可以重写默认字典），并创建要添加到项目的文件列表。ShouldAddProjectItem 会针对每个文件调用，并传递文件的完整物理路径。这些文件名结合了名称替换和文件重定向（通过 TargetFileName 属性）。使用此方法，您可以决定是否将文件包含在项目中。从此方法返回 true 会告诉模板系统添加文件并在原始模板文件中执行替换。
- 3. 所有文件添加完毕后，将调用 ProjectFinishedGenerating 或 ProjectItemFinishedGenerating 方法之一，具体取决于它是项目模板还是项模板。在这两种情况下，表示项目或项的自动化对象都会传递给相应的方法。
- 4. 对于模板清单文件中 OpenInEditor 属性设置为 true 的每个文件，都会调用 BeforeOpeningFile 方法，并传递表示该文件的自动化对象。
- 5. 最后，会调用 RunFinished 方法。

向导界面的实现其实并不像根据表 4-7 和刚才描述的步骤所显示的那样复杂。清单 4-10 展示了 Simple Comment Wizard 是如何完成这项工作的。

### 清单 4-10: CommentWizard.cs

```
using System.Collections.Generic;
using Microsoft.VisualStudio.TemplateWizard;
using EnvDTE;

namespace SimpleCommentWizard
{
    class CommentWizard: IWizard
    {
        public void BeforeOpeningFile(ProjectItem projectItem)
        {
        }

        public void ProjectFinishedGenerating(Project project)
        {
        }

        public void ProjectItemFinishedGenerating(ProjectItem projectItem)
        {
        }

        public void RunFinished()
        {
        }

        public void RunStarted(object automationObject,
            Dictionary<string, string> replacementsDictionary,
            WizardRunKind runKind, object[] customParams)
        {
            var form = new CommentSelector();
            form.ShowDialog();

            if (form.SelectedComment != null)
            {
                replacementsDictionary.Add("$headercomment$", form.SelectedComment);
            }
        }

        public bool ShouldAddProjectItem(string filePath)
        {
            return true;
        }
    }
}
```

*代码文件 [CommentWizard.cs] 可在 Wrox.com 上供下载*

如您所见，逻辑是通过向两个方法添加功能来实现的。ShouldAddProjectItem 对所有文件返回 true，而 RunStarted 实现了允许用户选择适当注释的逻辑。

RunStarted 显示用户界面，并使用 $headercomment$ 键将所选注释添加到替换字典中。

## 将向导与模板集成

现在所有拼图碎片都已就绪，您只需将它们组合在一起：

- 本章前面，您创建了基本命令行控制台项目模板。让我们将其更改为使用向导。
- 您拥有包含 CommentWizard 类的 SimpleCommentWizard 程序集，该类实现了向导功能。

要使向导在基本命令行控制台项目模板中工作，您必须遵循以下步骤：

- 1. 生成并将 SimpleCommentWizard.dll 插入到 GAC 中。如果您不记得如何操作，以下是帮助您的步骤：
   - a. 启动 Visual Studio 2010 命令提示符。如果您使用 Vista、Windows Server 2008 或 Windows 7，必须以管理员模式启动它。（您可以在“所有程序”菜单下的 Visual Studio 2010 > Visual Studio Tools 中找到它。）
   - b. 使用 cd 命令将当前文件夹设置为编译 SimpleCommentWizard.dll 的文件夹。
   - c. 使用 gacutil -i SimpleCommentWizard.dll 命令将程序集添加到 GAC 中。
- 2. 记下 SimpleCommentWizard.dll 程序集的全名，因为您需要它将向导与项目模板集成。最简单的方法是使用 gacutil -l SimpleCommentWizard 命令行，它会输出程序集的全名。
- 3. 修改 Basic Command Console.zip 中的 Program.cs 文件和模板清单，以集成向导和新的增强型项目模板。

最后一步需要一些变通方法，因为修改 .zip 存档中的文件并不容易。

做到这一点的最简单方法是将 Basic Command Console.zip 的内容提取到临时文件夹中。修改完成后，再次将临时文件夹压缩，并用它覆盖原始的 Basic Command Console.zip 文件。请记住以下几点：

> 压缩临时文件夹时，请选择文件夹中的所有文件并对其进行压缩（而不是压缩文件夹本身）。如果您压缩文件夹，模板系统将找不到清单文件并忽略您的模板。
> 您应覆盖的 Basic Command Console.zip 文件位于“我的文档”文件夹下的 Visual Studio 10\Templates\ProjectTemplates 中。

因此，通过在顶部添加以下行来修改 Program.cs 文件：

```
// ============================================================
// Headercomment$
// ============================================================
```

$headercomment$ 是文件头注释的占位符。向导的 RunStarted 方法将为 $headercomment$ 提供值。

让我们进行最后一步。将原始模板清单修改为清单 4-11 中所示的内容。

### 清单 4-11: 修改后的模板清单 (MyTemplate.vstemplate)

```
<VSTemplate Version="2.0.0"
xmlns="http://schemas.microsoft.com/developer/vstemplate/2005" Type="Project">
<TemplateData>
<Name>Basic Command Console Wizard</Name>
<Description>This console processes simple commands</Description>
<ProjectType>CSharp</ProjectType>
<ProjectSubType>
```

