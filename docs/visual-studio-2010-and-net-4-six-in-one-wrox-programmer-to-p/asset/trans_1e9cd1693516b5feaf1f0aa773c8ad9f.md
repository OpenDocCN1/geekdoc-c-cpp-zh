
- 项目类型根节点和伪文件夹节点在注册表中使用本地化名称、排序信息和文件夹嵌套信息进行描述。

- 模板文件夹节点层次结构遵循 ProjectTemplates 文件夹中文件夹的结构。对于计算机模板（随 Visual Studio 2010 安装的模板），位置是 Visual Studio 安装文件夹下的 Common7\IDE\ProjectTemplates\。对于用户模板，位置是 \My Documents\Visual Studio 10\Templates\ProjectTemplates\。这两个位置的文件夹层次结构将合并以创建项目类型层次结构。如果这些子文件夹中有 .vstdir 文件，它可以描述模板文件夹在其父级中的排序顺序。

当用户单击模板文件夹时，该文件夹中的所有模板都将显示。IDE 扫描文件夹中带有 .zip 扩展名和嵌入式模板清单的文件，以识别项目模板。找到合适的文件后，IDE 使用模板清单显示有关项目模板的信息（图标、名称、描述等）。

查看“新建项目”对话框，您会发现多个项目模板不仅出现在模板文件夹中，还出现在其他文件夹中。模板清单可能包含 <NumberOfParentCategoriesToRollUp> 条目，该条目可以声明模板还应显示的物理文件夹之上的父级类别级别。

## 了解项模板层次结构

“添加新项”对话框也使用分层方法列出可用的项模板，就像“新建项目”对话框一样。

当您向项目中添加新项时，承载项目的根类型决定了 ItemTemplates 下的物理文件夹。对于计算机模板（在 Visual Studio 2010 中安装的模板），位置是 Visual Studio 安装文件夹下的 Common7\IDE\ItemTemplates\。对于用户模板，位置是 \My Documents\Visual Studio 10\Templates\ItemTemplates。这两个位置的文件夹层次结构将合并以创建项目项类别层次结构。如果这些子文件夹中有 .vstdir 文件，它可以描述模板文件夹在其父级中的排序顺序。

Visual Studio 扫描此文件夹结构，查找带有模板清单的 .zip 文件，该清单声明该模板是项模板。它使用清单文件中的信息在特定文件夹中显示项模板。

根项目类型可能会筛选项模板。在注册表中，有代表项目类型的 Visual Studio 包的 AddNewItemFilters 项，该项可能列出应从列表中排除的模板目录或具体模板名称。模板清单文件中有两个名为 <TemplateID> 和 <TemplateGroupID> 的条目，可用于根据项目的根类型对项模板进行进一步筛选和分类。

## 模板清单文件

到目前为止，您知道清单文件是模板的关键组件。模板清单是带有 .vstemplate 扩展名的 XML 文件，Visual Studio 的模板系统主要将其用于以下目的：

- 它识别模板文件夹中的 .zip 文件不是简单的 .zip 存档，而是模板定义文件。
- 它使用清单在“新建项目”或“添加新项”对话框中显示有关模板的信息。
- 它检索要为新项目或项目项创建的项目列表。

以下讨论将详细描述清单文件的结构，并展示一些示例，帮助您执行与模板相关的常见任务。

### 清单文件的一般结构

.vstemplate 文件包含三个基本元素和两个可选元素，代表其一般结构：

```
<VSTemplate Type="Project" Version="2.0.0"
xmlns="http://schemas.microsoft.com/developer/vstemplate/2005">
<TemplateData>
</TemplateData>
<TemplateContent>
...
</TemplateContent>
<WizardExtension>
<WizardData>
...
</WizardData>
</WizardExtension>
</VSTemplate>
```

<VSTemplate> 元素具有一个 Type 属性，用于将模板标识为项目模板或项模板。它可以分别具有 Project 或 Item 的值。作为一种特殊的模板类型，它还可以具有 ProjectGroup 值，这将稍后说明。

Version 属性指定模板的版本号。自 Visual Studio 2005 以来，此值一直为 2.0.0。

以下是另外两个基本元素：

- <TemplateData> — 这为“新建项目”和“添加新项”对话框提供模板分类信息和显示特征。
- <TemplateContent> — 这指定模板中包含的文件。

Visual Studio 允许使用向导来为模板添加自定义功能。<WizardExtension> 和 <WizardData> 元素负责指定实现向导的程序集以及传递向导使用的信息。这两个元素是可选的。

让我们查看您之前创建的命令处理器项模板的清单文件。清单 4-5 显示了该文件。

### 清单 4-5：命令处理器项模板的清单

```
<?xml version="2.0.0" xmlns="http://schemas.microsoft.com/developer/vstemplate/2005" Type="Item">
<TemplateData>
<DefaultName>Command Processor.cs</DefaultName>
<Name>Command Processor</Name>
<Description>This item creates a command processor class</Description>
<ProjectType>CSharp</ProjectType>
<SortOrder>10</SortOrder>
<Icon>__TemplateIcon.ico</Icon>
</TemplateData>
<TemplateContent>
<References>
<Reference>
<Assembly>System</Assembly>
</Reference>
</References>
<ProjectItem SubType="" TargetFileName="$fileinputname$.cs"
ReplaceParameters="true">CommandProcessorItem.cs</ProjectItem>
</TemplateContent>
</VSTemplate>
```

与其在此处解释所有细节（这将很快完成），不如让我们解密此模板定义的内容。

### <TemplateData> 元素

此元素在提供模板分类和显示信息方面起着关键作用，还定义了一些影响“新建项目”和“添加新项”对话框行为的指针。<TemplateData> 没有属性，但它可能包含许多子元素。表 4-1 总结了负责模板显示特征的元素。

### 表 4-1：<TemplateData> 子元素 — 显示特征

| 子元素 | 描述 |
|---|---|
| `<Name>` | 此必需元素指定模板在“新建项目”或“添加新项”对话框中显示的名称。 |
| `<Description>` | 这指定模板在“新建项目”或“添加新项”对话框中显示的描述。此元素是必需的。 |
| `<Icon>` | 这指定用作模板图标的图像文件的路径和文件名，该图标出现在“新建项目”或“添加新项”对话框中。 |
| `<PreviewImage>` | 这指定用作在线模板预览图像的图像文件的路径和文件名。此预览图像显示在“新建项目”和“添加新项”对话框中，以及在 Visual Studio 库中。 |
| `<DefaultName>` | 此元素是必需的。对于项目，此元素指定存储项目的磁盘目录的名称。对于项，它指定源文件的文件名。 |
| `<ProvideDefaultName>` | 此可选元素指定 Visual Studio 项目系统是否会在“添加新项”或“新建项目”对话框中为模板生成默认名称。此元素的文本必须是 true 或 false，默认值为 false。 |
| `<Hidden>` | 此元素指定模板是否出现在“新建项目”或“添加新项”对话框中。此元素的文本必须是 true 或 false，默认值为 false。 |
| `<SortOrder>` | 此可选元素定义对话框中项目或项模板的顺序。对于用户模板，此项被忽略，因为它们始终按字母顺序排序。默认值为 100，所有值都必须是十的倍数。排序顺序值较低的模板会在“新建项目”或“添加新项”对话框中出现在排序顺序值较高的模板之前。 |
| `<NumberOfParentCategoriesToRollUp>` | 此可选值指定模板文件夹上方的父级类别数量，这些父级类别也会在“新建项目”或“添加新项”对话框中显示该模板。例如，如果带有此元数据的模板位于顶级 Visual C# 节点下方两个文件夹级别，并且此值设置为 2，则该模板还将出现在“新建项目”对话框的 Visual C# 类别节点下。如果未设置此节点，则模板仅出现在其物理位置所在的节点中。 |
| `<LocationFieldMRUPrefix>` | 这指定“新建项目”和“添加新项”对话框中最近使用的路径。 |
