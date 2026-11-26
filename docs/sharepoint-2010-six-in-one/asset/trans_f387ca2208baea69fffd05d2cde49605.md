

- **程序集:** 此元素可以包含一个或多个 Assembly 元素，用于定义程序集的位置和安装位置。该元素使用以下属性：

- **部署目标:** 可能的值为 GlobalAssemblyCache 和 WebApplication。此属性指示解决方案中包含的程序集将部署到何处。如果此值设置为 WebApplication，则程序集将部署到包含 SharePoint 站点的 IIS Web 应用程序文件夹的 bin 目录中。

- **位置:** 这是解决方案中程序集相对于柜文件根目录的位置（而非将在服务器上部署到的位置）。换句话说，传入诸如 Assembly\MyAssembly.dll 之类的值意味着 SharePoint 将在解决方案文件中查找名为 Assembly 的目录，该目录包含名为 MyAssembly.dll 的程序集。

- **程序集:** Assembly 元素可以包含两个其他子元素：SafeControls 和 ClassResources。

- **安全控件:** 此元素包含一个或多个 SafeControl 元素。部署解决方案时，SharePoint 会自动将解决方案清单文件中定义的 SafeControl 元素添加到 Web 应用程序的 web.config 文件中。SafeControl 元素可以具有以下属性：

- **程序集:** 完全限定的程序集名称。

- **命名空间:** 与程序集关联的命名空间。

- **安全:** 布尔值，如果目的是授权使用该程序集，则将其设置为 TRUE。将值设置为 FALSE 表示该程序集不安全，SharePoint 不得使用。

- **类型名称:** 与要使用的控件关联的程序集类型名称。如果传入星号 (*)，这将向 SharePoint 指示给定程序集和命名空间中可用的所有类型都是安全的（或不安全的，具体取决于 Safe 属性中指定的值）。

- **类资源:** 包含一个或多个 ClassResource 元素。在 SharePoint 中，“资源”一词可能有不同的含义。在此情况下，它并非专指存储在 .resx 扩展名文件中、包含文本翻译的资源文件。在此情况下，“资源”只是指给定控件或 Web 部件正常运行所需的任何文件，例如嵌入在 Web 部件中的图像。ClassResources 元素具有以下两个属性：

- **文件名:** 与程序集关联的资源文件的名称。

- **位置:** 资源文件相对于存放类资源文件的文件夹根目录的路径。例如，图像资源可能被分组到名为 Images 的文件夹中，因此 Location 属性的值将是 Images\MyImage.gif。

资源的放置位置取决于程序集的部署目标。如果程序集正在部署到 Web 应用程序，则类资源将部署到 Web 应用程序 IIS 目录中名为 wpresources 的文件夹的相对位置。如果程序集正在部署到 GAC，则类资源将放置在 Web 服务器上的 C:\Program Files\Common Files\Microsoft Shared\Web Server Extensions\wpresources 文件夹中，该文件夹作为名为 \_wpresources 的虚拟目录映射到 IIS Web 应用程序内。

下一个代码片段中的示例展示了一个解决方案，该解决方案包含名为 MyVisualWebPartSolution.dll 的程序集，该程序集存储在解决方案的根目录中，并将部署到 GAC。此解决方案清单指示 SharePoint 向 Web 应用程序的 web.config 文件添加 SafeControl 条目，以便它知道在 MyVisualWebPartSolution 程序集的 MyFirstFeature.MyFirstWebPart 命名空间中的任何类中执行代码是安全的。此程序集有一个名为 template.xsl 的类资源文件，该文件将部署到服务器上的全局 wpresources 文件夹中。

```xml
<Assemblies>
  <Assembly>
    <Location>MyVisualWebPartSolution.dll</Location>
    <DeploymentTarget>GlobalAssemblyCache</DeploymentTarget>
    <SafeControls>
      <SafeControl
        Assembly="MyVisualWebPartSolution, Version=1.0.0.0, Culture=neutral,
        PublicKeyToken=7fcad460df95f5d5"
        Namespace="MyFirstFeature.MyFirstWebPart" TypeName="*" />
    </SafeControls>
    <ClassResources>
      <ClassResource
        Location="Template.xsl" />
    </ClassResources>
  </Assembly>
</Assemblies>
```

代码片段 Manifest.xml

以下项目符号项和子项延续了本章前面开始的列表：

- **功能清单:** FeatureManifests 元素包含一个或多个 FeatureManifest 元素。每个 FeatureManifest 元素具有一个属性：Location。这是与解决方案一起部署的每个功能的 feature.xml 文件的位置，相对于柜文件。例如，如果解决方案包含名为 MyFeature 的功能，则 Location 属性值将是 MyFeature\Feature.xml。在解决方案清单文件中没有必要指定与每个功能关联的每个资产，因为该信息存储在每个功能的清单文件中。解决方案中的每个功能都将部署到服务器上的 ~/14/TEMPLATE/FEATURES 目录。

以下示例展示了如何引用 MyFeature 文件夹内的功能清单文件。

```xml
<FeatureManifests>
  <FeatureManifest Location="MyFeature\\Feature.xml" />
</FeatureManifests>
```

代码片段 Manifest.xml

- **根文件:** 此元素包含一个或多个 RootFile 元素。每个 RootFile 元素具有一个属性：Location。此属性指示文件将被复制到服务器上的何处，相对于文件系统上的 SharePoint 根文件夹。例如，要将配置文件部署到服务器上的 ~/14/CONFIG 目录，Location 属性值将设置为 CONFIG\MyConfigFile.config。请注意，您的文件必须在解决方案根目录的相同位置以及 ~/14/ 目录中存在。这意味着，要将配置文件部署到 Web 服务器上的 ~/14/CONFIG 目录，解决方案根目录中也必须包含一个名为 CONFIG 的文件夹，并且自定义配置文件必须放置在该文件夹中。

以下代码片段是 RootFiles 元素的示例，指示 SharePoint 将名为 MyConfigFile.config 的文件部署到 Web 服务器上的 ~/14/CONFIG 文件夹。

![](img/39df14430831d855c0b5afca90612649_180_0.png)

```
<RootFiles>
    <RootFile Location="CONFIG\\MyConfigFile.config" />
</RootFiles>
```

- **模板文件:** 此元素包含一个或多个 TemplateFile 元素。每个 TemplateFile 元素的工作方式与 RootFile 元素完全相同，只是模板文件将部署到 ~/14/TEMPLATE 文件夹的相对位置，而不是 ~/14/ 目录。与根文件一样，模板文件必须在解决方案中与服务器上将部署文件的位置相同的位置存在。

以下代码片段是 TemplateFiles 元素的示例，指示 SharePoint 将名为 MyUserControl.aspx 的文件部署到 Web 服务器上的 ~/14/TEMPLATE/CONTROLTEMPLATES 文件夹。

![](img/39df14430831d855c0b5afca90612649_180_1.png)

```
<TemplateFile
    Locations="CONTROLTEMPLATES\\MyUserControl.ascx" />
</TemplateFiles>
```

- **站点定义清单:** 此元素包含一个或多个 SiteDefinitionManifest 元素，用于将站点定义部署到服务器。SiteDefinitionManifest 元素与 RootFile 和 TemplateFile 元素具有相同的 Location 属性。此 Location 值指向要部署的自定义站点定义的位置，相对于解决方案的根目录。部署解决方案时，它将把文件夹复制到服务器上的 ~/14/TEMPLATE/SiteTemplates 目录中。

要使站点定义可用，它必须具有一个 XML 配置文件，并且该文件必须部署到服务器上 ~/14/TEMPLATE 目录中的特定于区域性的目录。特定于区域性的文件夹必须根据区域性的区域设置识别号命名。例如，站点定义配置文件的美式英文版本需要部署到 ~/14/TEMPLATE/1033/XML 目录。

