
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

As you can see, there are just minor modifications in the `<TemplateData>` section — now the name ends with `wizard`. The real change is the insertion of the `<WizardExtension>` section that contains two child elements:

- <Assembly>— This names the assembly where the class implementing the wizard logic is implemented. Here, an assembly name should be specified that can be resolved in the GAC. Use the name here you put down when inserting your assembly into the GAC. With simply copying, the name out from the listing prevents your wizard from working, because it probably has a different public key token.

- <FullClassName>— This specifies the full name of the class implementing the wizard logic to be used in the template. This class must be part of the assembly and implement the `IWizard` interface. As you might guess, one assembly can hold not only one but more wizard classes.

If you followed the steps in this section and copied the modified Basic Command Console.zip to the user project template folder, all pieces of the puzzle are now in the right place. Start Visual Studio 2010 and select File + New + Project. In the Visual C# root category, you will find the Basic Command Console Wizard. When you create the project, the wizard is displayed, as shown in Figure 4-19. Select the “AS IS” option and click OK.

After the project is generated, the Program.cs file opens and you can recognize the selected header comment:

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

Now you are ready to learn about template deployment.

## DEPLOYING TEMPLATES

While it is useful to create templates only for your own consumption, the value of templates can grow significantly when reused by a team or by a large community.

A few months after the release of Visual Studio 2008, Microsoft introduced Visual Studio Gallery (http://www.visualstudiogallery.com). This is a new portal for Visual Studio-related products and extensions, including free and paid accessories such as custom controls, tools and utilities, templates, starter kits, and so on. In a very short time, Visual Studio Gallery became a central place for the Visual Studio community members. As of this writing, about 1,400 components were available on the gallery, including more than 300 of them for free!

With the release of Visual Studio 2010, the value of this gallery has grown significantly. The new IDE has a new feature called Extension Manager that can be used to download and install tools, controls, and templates directly from Visual Studio Gallery. Also, the New Project and Add New Item dialogs were extended to browse templates uploaded to the gallery. When you find an online template you want to work with — or just want to try — you can immediately start using it.

In the following discussions, you will learn about the options from which you can choose when deciding to export your templates and make them available for your team, or even for the ecosystem formed by the developer community.

## Exporting and Importing Templates

Thus far in this chapter, you have created a few project and item templates, including a simple wizard. During these exercises, you have exported and imported templates several times. Mostly, you have used the Export Template Wizard, but you have also integrated your templates with Visual Studio manually.

### Manual Export

The .zip file representing a project template or an item template can be created and exported manually. You can either start from an existing template by extracting the .zip archive into a working folder, or by creating it from scratch. Here are a few hints to help you creating your templates manually:

- Copy all the files to be included in the template into the working folder, keeping the hierarchy of folders. If you have not prepared placeholders for replacements yet, you can do it now.

- Create the template manifest file. Be sure to use the correct information in the `<TemplateData>` section, and be sure to use the correct filenames and paths in the `<TemplateContent>` section. Do not forget that all paths should be relative to the working folder representing the .zip archive.

- Create icon and preview image files for the template. You can omit them, but, in this case, the default icon and no preview image will be used by the IDE for your template.

- When zipping the files, do not send the parent folder into the .zip archive! When Visual Studio scans the folders for templates, it would find your .zip file, but would not recognize it as a template definition because there would be no manifest file directly in the root of the archive.

### Using the Export Template Wizard

Earlier in this chapter, you used the Export Template Wizard, so you should have a solid understanding of it. As you saw, the wizard has four pages:

- Choose Template Type (Figure 4-12)

- Select Item To Export (Figure 4-13)

- Select Item References (Figure 4-14)

- Select Template Options (Figure 4-15)

When you create a project template, only the first page (Choose Template Type) and the last page (Select Template Options) are displayed by the wizard, while for item templates, all pages enable you to specify template data. You can use the wizard intuitively, because it provides enough help to tell what fields and options should be filled in. However, the last page (Select Template Options) requires some explanation.

Figure 4-20 shows the Select Template Options page filled in with tips to help you see where specific template information will be displayed.

![](img/82380937858cf194794c233587bd3c1e_153_0.png)

FIGURE 4-20: The Select Template Options wizard page

The Preview Image field is totally new in Visual Studio 2010. It allows you to assign an image (even bigger than the template icon) to your template, and this item is displayed in right pane of the New Project and Add New Item dialogs when the template is selected. This icon also can be used in the Visual Studio Gallery as a preview image of your shared extension. Figure 4-21 shows a sample of how the preview image is displayed for a template:

![](img/82380937858cf194794c233587bd3c1e_154_0.png)

FIGURE 4-21: Preview Image of a template

Figure 4-20 (the Select Template Options page) also shows you the output location with the full filename where your template will be exported. You can use this field to copy the filename for later use.

There are two useful checkboxes on this page that provide a couple of key options:

- You can tell the wizard that, in addition to exporting the template, you intend to immediately import it into Visual Studio.

- You can ask the wizard to display the output folder.

The exported template is copied to the Visual Studio 10\My Exported Templates directory under your My Documents folder. However, when you select the automatic import option, your template file will also be copied to the Visual Studio 10\Templates\ProjectTemplates or Visual Studio 10\Templates\ItemTemplates folder, depending on its type.

## Deploying the Template Files

In the meantime, your template contains a simple .zip file. If you want to deploy more templates, you can handle their .zip archives together. When you implement one or more custom template wizards, you must move assemblies representing them into the GAC, or to a location Visual Studio uses for assembly resolution.
