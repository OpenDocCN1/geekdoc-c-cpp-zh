A script is a sequence of MATLAB instructions that is stored in an M-file and saved. The contents of a script can be displayed in the Command Window using the `type` command. The script can be executed, or run, by simply entering the name of the file (without the `.m` extension).

Before creating a script, make sure the Current Folder (called “Current Directory” in earlier versions) is set to the folder in which you want to save your files.

The steps involved in creating a script depend on the version of MATLAB. In the most recent versions the easiest method is to click on “New Script” under the HOME tab. Alternatively, you can click on the down arrow under “New” and then choose Script (see Figure 3.1)

In earlier versions, one would click on File, then New, then Script (or, in even earlier versions, M-file). A new window will appear called the Editor (which can be docked). In the latest versions of MATLAB, this window has three tabs: “EDITOR”, “PUBLISH”, and “VIEW”. Next, simply type the sequence of statements (note that line numbers will appear on the left).

When finished, save the file by choosing the Save down arrow under the EDITOR tab or, in earlier versions of MATLAB, by choosing File and then Save. Make sure that the extension of .m is on the filename (this should be the default). The rules for file names are the same as for variables (they must start with a letter, after that there can be letters, digits, or the underscore). For example, we will now create a script called `script1.m` that calculates the area of a circle. It assigns a value for the radius, and then calculates the area based on that radius.

![](bbox=[0.28, 0.65, 0.91, 0.9])

FIGURE 3.1 Toolstrip and editor