

- 9. 在解决方案资源管理器中选择名为 Module1 的模块，并将其重命名为 Page Layouts。删除模块内名为 Sample.txt 的文件。

- 10. 打开模块内的 Elements.xml。你应该会看到一个模块元素，其内容为 `<Module Name="Page Layouts">`。向该模块添加以下属性，告知 SharePoint 该模块中的文件将部署到主页面库（其 URL 为 /_catalogs/masterpage）：`Url="catalogs/masterpage"`。你的新模块元素现在应如下所示：`<Module Name="Page Layouts" Url="_catalogs/masterpage">`。

- 11. 在解决方案资源管理器中右键单击项目，选择 Add ➤ New Item。添加一个新文本文件（位于 C# ➤ General 部分下），但将其命名为 Bio.aspx。（如果你尝试使用默认项目项模板添加 ASPX 页面，Visual Studio 还会添加一个代码隐藏文件，在此情况下你不需要。）

- 12. 打开 SharePoint Designer。打开你在上一个示例中创建的 Biography.aspx 页面布局，并以高级模式对其进行编辑。复制整个页面标记，并将其粘贴到你在 Visual Studio 中刚刚创建的 Bio.aspx 页面中。

- 13. 查看 Visual Studio 中 Bio.aspx 页面的 Page 指令。（这是第一行代码，以 `<%@ Page` 开头。）向行尾滚动。如果找到以下文本，请将其删除：`meta:progid="SharePoint.WebPartPage.Document" meta:webpartpageexpansion="full"`。（如果不删除这些标记，SharePoint 会认为你的页面已从其原始版本自定义，即使实际上并未自定义。）

- 14. 现在查看新页面中的标记。找到以 `<PublishingWebControls:RichImageField>` 开头的控件。请注意，该控件的 FieldName 属性实际上是一个 GUID。为了使字段更易读，可以将此值替换为字段的内部名称。在我们的 Visual Studio 解决方案中，我们的字段内部名称为 BioImage。将 FieldName 属性中找到的 GUID 替换为单词 BioImage，因此你的控件现在应如下所示：`<PublishingWebControls:RichImageField FieldName="BioImage" runat="server" id="RichImageField"/> </PublishingWebControls:RichImageField>`。

- 15. 对 `<SharePointWebControls:TextField />` 控件重复相同的过程，将 FieldName 属性值替换为单词 Title。

- 16. 重复相同的过程，这次将 `<PublishingWebControls:RichHtmlField />` 控件的 FieldName 属性值替换为 Bio Data 字段的内部名称 BioData。

- 17. 接下来，打开 Page Layouts 模块内的 Elements.xml 文件。请注意，你的新 Bio.aspx 文件已被添加到你在之前步骤中编辑的父级 Module 元素中。

- 18. File 元素的 url 属性默认值为 Page Layouts/Bio.aspx。从 URL 中删除 Page Layouts/，使新属性如下所示：`Url="Bio.aspx"`。（如果不进行此更改，SharePoint 将尝试将你的页面布局部署到主页面库内名为 Page Layouts 的文件夹中。）

- 19. 向 File 元素添加以下属性：`Type="GhostableInLibrary"`。（如果没有此属性，在选择布局时你将看不到该页面布局。）你的新 File 元素现在应如下所示：<File Path="Page Layouts\\Bio.aspx" Url="Bio.aspx" Type="GhostableInLibrary" />。

- 20. 目前为止，此操作只会在主页面库中预配一个列表项。接下来你需要做的是为页面布局文件分配属性。这些属性将告知 SharePoint 页面布局的名称、页面布局的预览图片以及页面布局关联的内容类型等信息。在 File 元素内添加以下元素：

```
<Property Name="Title" Value="Biography Page Layout" />
<Property Name="ContentType" Value="$Resources:cmscore,contenttype_pagelayout_name;" />
<Property Name="PublishingPreviewImage" Value="$SiteCollection/_catalogs/masterpage/Preview Images/Bio.jpg, -SiteCollection/_catalogs/masterpage/Preview Images/Bio.jpg" />
<Property Name="PublishingAssociatedContentType" Value="*;#Bio;#0x010100C568DB55D9D3A04D9B2EFD9C66668F9207948130C3DB064584E219954237AF39003263756B51a4dd909b9c3e00bF118e3;#" />
```

- 21. 打开 Biography 内容类型内的 Elements.xml 文件。复制 ContentType 元素的 ID 属性。

- 22. 返回你刚才在 Page Layouts 模块中修改的 Elements.xml 文件。找到名为 PublishingAssociatedContentType 的属性。将你在上一步中复制的内容类型 ID 插入到 PublishingAssociatedContentType 属性值字符串中，位置在 ";#Bio;#" 和字符串末尾的 ";#" 之间。你的新属性值可能如下所示：<Property Name="PublishingAssociatedContentType" Value="*;#Bio;#0x010100C568DB55D9D3A04D9B2EFD9C66668F9207948130C3DB064584E219954237AF39003263756B51a4dd909b9c3e00bF118e3;#" />。

- 23. 请注意，你添加到 File 元素的一个属性名为 PublishingPreviewImage。该属性指定页面布局具有一个名为 Bio.jpg 的预览图片，该图片存储在主页面库内名为 Preview Images 的文件夹中。你需要创建这个新文件夹，并将预览图片添加到你的解决方案包中。为此，在解决方案资源管理器中右键单击 Page Layouts 模块，选择 Add -> New Folder。将文件夹命名为 Preview Images。

- 24. 为你的新页面创建一个缩略图并将其命名为 Bio.jpg。将新图片添加到 Preview Images 文件夹中。

- 25. 打开 Page Layouts 模块内的 Elements.xml 文件。请注意，Visual Studio 已为你添加了对该新图片的引用。但是，你需要进行一些修改。首先，修改新 File 元素的 Url 属性值，从属性值中删除 Page Layouts/，使新属性如下所示：Url="Preview Images/Bio.jpg"。另外，向 File 元素添加 Type="GhostableInLibrary" 属性。

- 26. 现在你已创建站点列、内容类型和页面布局，可以修改你将使用的功能了。将功能文件夹从 Feature1 重命名为 Wrox.SixOne.PageLayouts。

- 27. 打开功能设计器，从标题中删除单词 Feature1。为功能添加描述："将 Biography 站点列、内容类型和页面布局部署到站点集中。" 将范围设置为 Site。确保功能中的项目按以下顺序列出：Fields, Biography, Page Layouts。（如果未按正确顺序列出，当功能激活时，如果 SharePoint 尝试在内容类型和站点列就位之前预配页面布局，将抛出错误。）保存对功能的更改。

- 28. 生成你的项目并将其部署到服务器。现在你应该能够使用 Bio 内容类型和名为 Bio Page Layout 的页面布局创建新页面。当你尝试从可用页面布局中选择新布局时，应该能看到你的预览图片。请注意，与在 SharePoint Designer 中创建页面布局不同，你的页面布局已签入、已批准并可供使用。

## 摘要

本章介绍了在 SharePoint 发布站点中创建、编辑、审批和发布新页面的过程。它还介绍了发布站点的一些配置设置，例如在页面库中配置版本控制和审批。你学习了如何使用内容查询 Web 部件从站点集的其他位置检索内容。你了解了 SharePoint 的一些高级功能，例如匿名访问配置、内容部署和变体站点。最后，你了解了如何使用 SharePoint Designer 或 Visual Studio 2010 创建页面布局。

## 第四部分

## 业务连接服务

- ▶ 第 10 章：业务连接服务简介
- ▶ 第 11 章：使用业务连接服务构建解决方案

