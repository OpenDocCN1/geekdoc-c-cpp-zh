# Creating a New Spyder Project

Let's make a new Spyder project to use in this chapter. If you need a refresher on Spyder projects, see “Using Project Files and Folders” on page 68.

To begin, start Spyder (either from the Start menu or from Anaconda Navigator) and then, in the top toolbar, click Projects ▶ New Project. In the Create New Project dialog that opens (Figure 12-1), make sure the Location box includes your home directory, set the Project name to file_play, and then click the Create button.

![](bbox=[0.23, 0.23, 0.73, 0.43])

Figure 12-1: The Spyder Create New Project dialog

You should now see this new folder in Spyder’s File Explorer pane.

# Working with Directory Paths

Before you can work with files and folders (also called directories), you’ll need to know how to find them and where to save them. And to do that, you’ll need an address, otherwise known as a directory path.

A directory path is a string of characters used to uniquely identify a location in a directory structure. A path starts with a root directory designated by a letter (such as C:) in Windows and a forward slash (/) in Unix-based systems. Additional drives in Windows are assigned a different letter than C:, those in macOS are placed under /volume, and those in Unix under /mnt (for “mount”).

Pathnames appear differently depending on the operating system. Windows separates folders with a backslash (\), whereas macOS and Unix systems use a forward slash (/). Folders and filenames are also case sensitive in Unix.

These differences between operating systems can pose problems if you’re trying to write code that can run on any system. If you’re writing a program in Windows and enter pathnames with backslashes, other platforms won’t recognize the paths. Fortunately, Python provides standard library modules such as os and pathlib to help you deal with this.