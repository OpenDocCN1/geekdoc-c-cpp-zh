The <SkippedSourceFiles> tag should be empty for projects created using the template project, because no files were skipped when making the template. However, if you decide to link existing projects to the source project (as described in Section 16.1, “Preparation”), skipped files may be an issue. You cannot use the Flare interface to add files to this element after you have set up global project linking; the only files that appear here are those skipped on the initial import.

+   • <GeneratedFiles> – Identifies the imported files in the current, derived project.

Note that the <GeneratedFiles> element points to files in the derived project; all of the other elements point to files in the source project. With one exception, the Source attribute in each case contains a path relative to the .flimpf file, which is located in the Projects\Imports directory of the derived project. The exception is the <Files> element, which contains the absolute path to the project file in both the Source and AbsoluteSource attributes of its <Url> element.

# Removing the .flimpf1 file

MadCap does not document how to disconnect a derived project from its source project. The easiest way to do this is to remove the .flimpf1 file. This does not remove link-related items from the .flprj file. Leaving them there does no harm, but you can manually remove these elements after you have removed the .flimpf file.

[16] The Flare UI is the only way to set a target as the primary target. There is no corresponding XML file attribute. Because of this, you may discover that a project created from a template has a different primary target than the template.