project. If you find that there are files on this screen that you do not want to import, return to the previous screen and exclude them.

# Warning

As the Flare documentation suggests, this screen is your last chance to avoid overwriting files. However, skipping files by unclicking the check box on this screen does not permanently exclude them. Flare imports skipped files when it executes auto-sync. If you do not want a file to be imported into a derived project, use one of the methods described in Section 16.2, “Excluding files” to permanently exclude that file.

If you are happy with the files shown on the Accept Imported Documents screen (Figure 16.2), click Accept to confirm the import. The imported files should show up in the UI with a link icon, unless you are using source control with Flare.

If you have imported some files that you do not need, remove them using the method described in Section 15.1.1, “Removing links” After you remove files, open the Project Import Editor. The Removed Links tab should display the removed files. Note that files that are excluded on import do not show up on this tab. For a description of the changes at an XML level, see Section 15.3, “Understanding imported projects”.

If you are using version control software, don’t commit changes until you have tested your updated project. The best way to test your changes is to generate output and examine it using the Project Analysis tool (see Section 9.6.1, “Using Project Analysis” for details).

[17] You can use the FC command from the Windows command line to examine the differences between the source and local projects.