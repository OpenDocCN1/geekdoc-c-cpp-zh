
## Removing the .flimpf file

The <SkippedSourceFiles> tag should be empty for projects created using the template project, because no files were skipped when making the template. However, if you decide to link existing projects to the source project (as described in Section 16.1, “Preparation”), skipped files may be an issue. You cannot use the Flare interface to add files to this element after you have set up global project linking; the only files that appear here are those skipped on the initial import.

- <GeneratedFiles> – Identifies the imported files in the current, derived project.

Note that the <GeneratedFiles> element points to files in the derived project; all of the other elements point to files in the source project. With one exception, the Source attribute in each case contains a path relative to the .flimpf file, which is located in the Projects\Imports directory of the derived project. The exception is the <Files> element, which contains the absolute path to the project file in both the Source and AbsoluteSource attributes of its <Url> element.

MadCap does not document how to disconnect a derived project from its source project. The easiest way to do this is to remove the .flimpf file. This does not remove link-related items from the .flprj file. Leaving them there does no harm, but you can manually remove these elements after you have removed the .flimpf file.

[16] The Flare UI is the only way to set a target as the primary target. There is no corresponding XML file attribute. Because of this, you may discover that a project created from a template has a different primary target than the template.

## Chapter 16. Linking Existing Projects

Once you have used your template project for a while, you may want to link existing projects to the source project, too. There are benefits to having as many projects as possible linked to your source project. The more linked files you have, the less time you need to spend on maintenance.

Linking existing projects to a source project carries some risks and requires careful consideration. When you create a new project from the linked template, there are no existing files to accidentally overwrite. However, an existing project may contain files that have the same name as files in the source project; you do not want to accidentally overwrite such files. If you take care in linking existing projects to your source project, you can avoid mishaps.

### 16.1. Preparation

Before you start, backup the project you are changing. You can create a zipped copy either from within Flare or by using an external program. If you are using version control software, commit any outstanding changes and note the latest revision number in case you need to revert changes.

In addition to backing up your project, you should consider the following guidelines:

- If possible, start with a small project.
- Review all the files in the project. For files that have the same name as files in the source project, decide whether you want to retain the original, merge changes from the existing project to the source project, or overwrite the existing file with the source project file. You can also change the name of the file in the existing project. Be sure to do this through the Flare interface so that changes to any related files are made automatically.[17]
- Identify files that have content that you want to merge into the source project for this and other projects to share. For these files, make the source file the merged master copy and overwrite the copy in the existing project. For example, if you find just a few differences between the existing project CSS file and the source CSS file, you may want to copy the differences to the source file so you can include the changes in other projects that link to the source project.
- Look at the source project and identify any project files that you want to exclude. Pay particular attention to TOC files, variable set files, page layouts, and CSS files. Using a naming convention for files in the source project helps to avoid accidentally overwriting such files.
- If there are no name conflicts, you can import all files and then unlink and delete the files you don't want. Unlinked files become excluded files.
- By definition, the stub files in the source project are starter files. You will doubtless want to exclude these files because an existing project already has content in these files. Consider adding a condition to your source project that identifies stub files and associating this condition with your stub files. This makes it easier to exclude stub files, reducing the likelihood of overwriting existing files. Using conditions is discussed in detail in Section 16.2.3, “Excluding files using conditions”

### 16.2. Excluding files

When you create a new project from a linked template, it’s impossible to overwrite a file. However, this is a danger when you link a source project to an existing project. To avoid this, you need to be able to permanently exclude files, which you can do in the following ways:

#### 16.2.1. Omitting files from the Include Files list

If a file does not appear in the Include Files: list, Flare will not import it into the derived project. You can identify files by name or use the wild card character, *, to identify a pattern for files you wish to include.

#### 16.2.2. Adding files to the Exclude Files list

If a file appears in the Exclude Files: list, Flare will not import it into the derived project. As with included files, you can identify files by name or use the wild card character to exclude files that match a pattern.

If files match both an inclusion pattern and an exclusion pattern, they will be excluded. For example, if *.* is an inclusion pattern and *.fltoc is an exclusion pattern, no Flare TOC files will be imported.

#### 16.2.3. Excluding files using conditions

In the Global Project Linking Guide[MadCap Global, 2016], Flare recommends that you use conditions to manage files you plan to import using global project linking. Despite this recommendation, conditions have limited applicability when you create a derived project from a template project because you import all the files in the source directory. However, when you upgrade an existing project to become a linked project, conditions make much more sense.

You use conditions with project linking in the same way you use conditions to include or exclude content when you generate output. For example, if you have topics that are appropriate only for print output, you create a PrintOnly condition and add this condition to relevant topics and targets. You can control which files are imported from a source project using the same method.

Add a condition to a file by right clicking it (in either the Project Organizer or the Content Explorer window), choosing Properties, and then using the Conditional text tab. Once you have applied a condition, you can include or exclude files based on this condition. You can also exclude all files that have not been assigned a condition.

### Note

In Section 10.2.1.1, “Conditions and TOC files”, we saw that placing a condition on the `<CatapultToc>` tag of a Flare TOC file has no effect when Flare generates output. However, you can use a condition on this tag to tell Flare whether to import a TOC file, which explains why Flare allows you to set a condition in this location.

When you import a source project into an existing project, it is unlikely that you will need stub files. Existing projects don’t need files that are, by definition, starter files. For this reason, it might make sense to create a condition and assign it to all stub files in the source project. When you import the source file you can then exclude any files that have this condition.

### Note

You might also consider the reverse. Create a condition that identifies all non-stub files and only import those files. If you associate a distinctive color with this condition, you can easily identify linked files. This solution is especially attractive if you use version control with Flare, since the version control icon in Flare takes precedence over the link icon.

Using conditions to exclude files has the further advantage that you do not need to identify excluded files in your existing projects, which you would have to do if you used the Include Files or Exclude Files lists. Instead, you need only identify them in the source project. Using conditions simplifies maintenance because it reduces the need to name excluded files in the Exclude Files list. However, you may need this mechanism to exclude files that would normally be imported but which you do not want to import for a particular existing project.

## Property files

If you add a condition to a Flare topic, Flare adds the attribute `MadCap:conditions` to the `<html>` tag. When Flare cannot add an attribute to a file – for example, image files – it creates a separate XML properties file to define the condition. Flare gives the properties file the same name as the original file, adding the `.props` file extension. Here is an example of a `.props` file:

```
<?xml version="1.0"?>
<fileProperties conditions="General.Stub" />
```

This is how Flare keeps track of conditions associated with non-native files. From within Flare
