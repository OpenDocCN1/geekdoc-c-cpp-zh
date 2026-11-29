| CHILD ELEMENT | DESCRIPTION |
|---|---|
| `<SupportsMasterPage>` | This optional element is used only for web item templates, and specifies whether or not the Select Master Page checkbox is enabled on the Add New Item dialog box. The text of this element must be either `true` or `false`, and the default is `false`. |
| `<SupportsCodeSeparation>` | This optional element is used only for web item templates, and specifies whether or not the "Place code in separate file" check box is enabled in the Add New Item dialog box. The text of this element must be either `true` or `false`, and the default is `false`. |
| `<SupportsLanguageDropDown>` | This optional element is used only for web item templates and specifies whether or not the Language option is enabled in the Add New Item dialog box. This option enables you to choose the programming language of the new item that you want to create from the template. The text of this element must be either `true` or `false`, and the default is `false`. |

Table 4-4 summarizes `<TemplateData>` child elements that are specific to project templates.

# TABLE 4-4: `<TemplateData>` Children — Project Template Specific Elements

| CHILD ELEMENT | DESCRIPTION |
|---|---|
| `<BuildOnLoad>` | This element specifies whether to build the solution when a project is created from the template. The text of this element must be `true` or `false`, and the default is `false`. |
| `<CreateInPlace>` | This specifies whether to create the project and perform parameter replacement in the specified location, or perform parameter replacement in a temporary location and then save the project to the specified location. If the value of this element is `true` (this is the default), the project is created, and parameter replacement is performed in the location specified in the New Project dialog box. If `false`, parameter replacement is performed in a temporary location, and the project is then copied to the specified location. |
| `<CreateNewFolder>` | This specifies whether a containing folder is created on instantiation of the project. The text of this element must be either `true` or `false`, and the default is `true`. The project system hosting the specified template must support this option. |