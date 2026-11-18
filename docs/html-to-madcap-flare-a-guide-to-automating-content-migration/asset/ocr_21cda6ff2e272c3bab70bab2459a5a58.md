# # Chapter 12. Scripting Creation of Projects

Despite what you may have learned from Harry Potter, wizards aren’t all they’re cracked up to be. They make it easy to perform one-time operations, but if you have many projects to import, it makes sense to create a script. Some tasks cannot be automated, but many tasks can be scripted and creating projects in this way can save time and improve accuracy.

So far, we have seen how it is possible to:

+   - Create a Flare TOC from an existing HTML ToC
+   - Create a Flare glossary file from an HTML glossary
+   - Copy HTML files directly into a project
+   - Use your own CSS files within a Flare project

This chapter describes the tasks you need to perform and identifies the XML files you need to change in order to create a complete Flare project. It does not provide sample scripts; any sample script would require extensive editing to meet your needs.

If you can manipulate HTML files as described in earlier chapters, then creating a new Flare project with a script can be fairly straightforward. The first step is to export a project that you can use as a project prototype.

# ## 12.1. Exporting a project

If you have an existing project with settings that you commonly employ, you can export this project to create a prototype. You could do this by copying selected files from the `Content` and the `Project` directories, but it is much easier to use the Flare interface.

To create a prototype project from the Flare interface, choose the Export Project option found under the File menu. This opens the export project wizard.

On the initial screen, assign a name to your prototype and choose a New Project Path. In the Export From drop-down list box, choose the Select Files option. This allows you to select any or all files or directories from the `Content` and `Project` directories.

You also need to choose an output type from the Output: drop-down list box. The options are: Zip Files, Project Files, Project Template, and Augmented Reality Project. Choose Project Files and, if you plan to make similar prototypes from other projects, check the Save settings check box.

You next have the option to convert variables and snippets to text. This option embeds the contents of variables and snippets in place. Use this option when your content files reference variables or snippets, but you don’t want to export the files that contain those