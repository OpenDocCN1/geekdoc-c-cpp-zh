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

+   <Assembly>— This names the assembly where the class implementing the wizard logic is implemented. Here, an assembly name should be specified that can be resolved in the GAC. Use the name here you put down when inserting your assembly into the GAC. With simply copying, the name out from the listing prevents your wizard from working, because it probably has a different public key token.

+   <FullClassName>— This specifies the full name of the class implementing the wizard logic to be used in the template. This class must be part of the assembly and implement the `IWizard` interface. As you might guess, one assembly can hold not only one but more wizard classes.