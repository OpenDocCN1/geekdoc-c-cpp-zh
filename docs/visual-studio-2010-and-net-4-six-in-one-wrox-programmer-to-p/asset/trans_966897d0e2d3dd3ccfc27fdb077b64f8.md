

更多项目。`<VSTemplate>` 元素的 Type 特性应设置为 `ProjectGroup`，以表明清单描述的是多项目模板：

```xml
<VSTemplate Version="2.0.0" Type="ProjectGroup"
xmlns="http://schemas.microsoft.com/developer/vstemplate/2005">
```

使用多项目模板会在同一解决方案中创建更多项目。当从“新建项目”对话框中创建基于多项目模板的项目时，模板中的每个项目都会添加到解决方案中。

多项目模板必须包含以下项目，并压缩为 .zip 文件：

- 整个多项目模板的根 .vstemplate 文件 — 此根清单文件包含“新建项目”对话框显示的元数据，并指定在本模板中查找各项目 .vstemplate 文件的位置。此文件必须位于 .zip 文件的根目录下。

- 包含完整项目模板所需文件的一个或多个文件夹 — 这包括项目的所有代码文件，以及模板的 .vstemplate 文件。

.zip 存档的根目录只能包含根 .vstemplate 文件，所有其他 .vstemplate 文件都应放在存档内的子文件夹中。

例如，包含两个项目（WinFormsApp 和 FormLibrary）的多项目模板 .zip 文件可能包含以下文件和目录：

- Application.vstemplate: 根 .vstemplate 文件

- WinFormsApp\WinFormsApp.vstemplate: WinFormsApp 项目的 .vstemplate 文件

- WinFormsApp\WinFormsApp.csproj

- WinFormsApp\Properties\AssemblyInfo.cs

- WinFormsApp\MainForm.cs

- WinFormsApp\MainForm.Designer.cs

- FormLibrary\FormLibrary.vstemplate: FormLibrary 项目的 .vstemplate 文件

- FormLibrary\FormLibrary.csproj

- FormLibrary\Properties\AssemblyInfo.cs

- FormLibrary\UserEntities.cs

- FormLibrary\SystemEntities.cs

要描述此多项目模板，可以将 `<ProjectCollection>` 元素嵌套到 `<TemplateContent>` 中。可以在 `<ProjectCollection>` 中嵌套以下元素：

- `<ProjectTemplateLink>` — 此元素表示多项目模板中的一个项目。它包含必需的 ProjectName 特性，用于指定项目名称。此元素的值是 .zip 存档中特定项目模板 .vstemplate 文件的路径。

- `<SolutionFolder>` — 此元素表示多项目模板中用于分组项目的虚拟解决方案文件夹。它具有必需的 Name 特性，用于指定解决方案文件夹名称。该元素可以递归地进一步嵌套 `<SolutionFolder>` 和 `<ProjectTemplateLink>` 元素，以表示解决方案文件夹和项目的层次结构。

### 清单 4-6: Application.vstemplate

```xml
<VSTemplate Version="2.0.0" Type="ProjectGroup"
    xmlns="http://schemas.microsoft.com/developer/vstemplate/2005">
  <TemplateData>
    <CreateNewFolder>true</CreateNewFolder>
    <Name>Multi-project Application</Name>
    <DefaultName>MultiProjectApp</DefaultName>
    <Description>Demonstrates how a multi-project template looks like</Description>
    <Icon>MultiProjAppIcon.ico</Icon>
  </TemplateData>
  <TemplateContent>
    <ProjectCollection>
      <ProjectTemplateLink ProjectName="Application project">
        WinFormsApp\\WinFormsApp.vstemplate
      </ProjectTemplateLink>
      <ProjectTemplateLink ProjectName="Library project">
        FormLibrary\\FormLibrary.vstemplate
      </ProjectTemplateLink>
    </ProjectCollection>
  </TemplateContent>
</VSTemplate>
```

如清单 4-6 所示，两个 `<ProjectTemplateLink>` 元素的值只是引用所包含的项目 .vstemplate 文件。

可以使用解决方案文件夹对多项目模板中的项目进行分组。假设你已为 WinFormsApp 和 FormLibrary 创建了单独的解决方案文件夹，则可以使用 `<SolutionFolder>` 节点来指定项目的虚拟位置：

```xml
<TemplateContent>
  <ProjectCollection>
    <SolutionFolder Name="Application">
      <ProjectTemplateLink ProjectName="Application project">
        WinFormsApp\\WinFormsApp.vstemplate
      </ProjectTemplateLink>
    </SolutionFolder>
    <SolutionFolder Name="Libraries">
      <ProjectTemplateLink ProjectName="Library project">
        FormLibrary\\FormLibrary.vstemplate
      </ProjectTemplateLink>
    </SolutionFolder>
  </ProjectCollection>
</TemplateContent>
```

无法使用导出模板向导创建多项目模板。你必须手动建立多项目结构和所需的清单文件。实际上，你可以将各个项目的模板导出为 .zip 存档，但必须手动编写根 .vstemplate 文件，并手动重新打包 .zip 存档。

## 自定义模板

“新建项目”和“添加新项”对话框为项目模板提供了非常有限的自定义功能。你可以在模板文件内容中使用占位符，将其替换为对话框中指定的项目或项名称。然而，在许多场景中，这些简单的替换无法提供合适的解决方案。

在本节中，你将了解以下两种自定义技术：

- 使用自定义参数 — 可以通过指定占位符及其当前替换值，向模板清单添加自定义参数。

- 自定义模板向导 — 可以开发一个在使用模板时运行的向导。此向导可以从用户处收集信息，并根据此信息启动操作。

这两种技术都非常有用，尤其是提供高级自定义机会的模板向导。

### 模板参数

在迄今所示的示例中，你已经使用了 `$safeprojectname$` 和 `$safeitemname$` 模板参数。还有几个预定义参数，如表 4-6 所示。

### 表 4-6: 模板参数

| 参数 | 说明 |
| :--- | :--- |
| clrversion | 公共语言运行时 (CLR) 的当前版本。 |
| guid[1-10] | 用于项目文件或任何其他源文件的 GUID 值。最多可指定十个唯一 GUID（例如，guid1）。Visual Studio 生成 GUID 值并一致替换它们（例如，guid1 的每个出现处都替换为相同的值）。 |
| itemname | 用户在“添加新项”对话框中提供的名称。默认扩展名会自动从名称中删除。 |
| machinename | 当前计算机名称。 |
| projectname | 用户在“新建项目”对话框中提供的名称。 |
| registeredorganization | HKLM\Software\Microsoft\Windows NT\CurrentVersion\RegisteredOrganization 的注册表项值。 |
| rootnamespace | 当前项目的根命名空间。此参数用于替换添加到项目中的项中的命名空间。 |
| safeitemname | 用户在“添加新项”对话框中提供的名称，所有不安全字符已删除，空格替换为下划线。 |
| safeprojectname | 用户在“新建项目”对话框中提供的名称，所有不安全字符已删除，空格替换为下划线。 |
| time | 当前时间，格式为 DD/MM/YYYY 00:00:00。 |
| userdomain | 当前用户域名。 |
| username | 当前用户名。 |
| webnamespace | 当前网站的名称。此参数用于 Web 窗体模板，以保证唯一的类名。如果网站位于 Web 服务器的根目录中，此模板参数将解析为 Web 服务器的根目录。 |
| year | 当前年份，格式为 YYYY。 |

### 自定义模板参数

`<TemplateContent>` 元素有一个名为 `<CustomParameters>` 的可选子元素，如果模板是项目模板或项模板，可以独立使用它。`<CustomParameters>` 是一个容器，可以包含一个或多个 `<CustomParameter>` 元素，每个元素包含两个必需特性：Name 和 Value。`<CustomParameter>` 描述一个占位符替换，其中 Name 是要用 Value 替换的占位符。

假设清单文件中有以下 `<TemplateContent>` 部分：

```xml
<TemplateContent>
    <Project ...>
        <CustomParameters>
            <CustomParameter Name="$ClassName$" Value="EventClass" />
            <CustomParameter Name="$IdPropertyType$" Value="Long" />
            <CustomParameter Name="$IdProperty$" Value="SeqNo" />
            <CustomParameter Name="$DisplayNameProperty$" Value="ShortName" />
        </CustomParameters>
    </Project>
</TemplateContent>
```

