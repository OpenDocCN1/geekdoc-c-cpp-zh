# LISTING 4-5: Manifest of the Command Processor Item Template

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

Instead of explaining all the details here (which will be done shortly), let's decrypt what this template definition is about.

# The <TemplateData> Element

This element plays a key role in providing categorization and display information about the template, and also defines a few pointers influencing the behavior of the New Project and Add New File dialogs. <TemplateData> has no attributes, but it may contain many child elements. Table 4-1 summarizes elements responsible for the display characteristics of the template.

# TABLE 4-1: <TemplateData> Child Elements — Display Characteristics

| CHILD ELEMENT | DESCRIPTION |
|---|---|
| `<Name>` | This required element specifies the name of the template as it appears in the New Project or Add New Item dialogs. |
| `<Description>` | This specifies the description of the template as it appears in either the New Project or Add New Item dialog box. This element is required. |
| `<Icon>` | This specifies the path and the filename of the image file that serves as the icon for the template, which appears in either the New Project or the Add New Item dialog box. |