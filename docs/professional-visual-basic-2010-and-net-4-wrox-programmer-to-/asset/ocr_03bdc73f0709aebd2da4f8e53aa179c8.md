Add File Search item from the Action menu. The new item should be given a meaningful name, so enter Word2007Search (refer to Figure 34-12).

# Modifying the File Search Properties

Like most items contained within the editors mentioned in this chapter, the new file search item has a set of properties that you can modify using the Properties window. The properties of the file search item determine the criteria that will be used when searching for the file. Most of the properties are self-explanatory and have been covered in previous sections, so they are not covered here.

In this example, you need to search for the Microsoft Word 2007 executable, which means that a number of these properties need to be modified to match your own search criteria.

The first property that requires modification is FileName. In this case, you are searching for the Microsoft Word 2007 executable, so enter winword.exe as the value for this property. Previous versions of Microsoft Word used the same filename.

There is no need to search for the file from the root of the hard drive. The Folder property can be used to define the starting folder for the search. By default, the value is [SystemFolder], which indicates that the search will start from the Windows system folder. There are several of these built-in values; if you are interested, you can see what these folders correspond to in the section “Adding Special Folders.”

In this example, you do not want to search the Windows system folder because Microsoft Word is usually installed in the Program Files folder. Set the value of the Folder property to [ProgramFilesFolder] to indicate that this should be your starting folder.

When the search begins, it will search only the folder specified in the Folder property, as indicated by the default value (0) of the Depth property. The Depth property is used to specify how many levels of subfolders are searched for the file in question, beginning from the starting folder specified. Note that there are performance issues associated with the Depth property. When a search is performed for a file that is very deep in the file system hierarchy, it can take a long time to find the file. Therefore, wherever possible, use a combination of the Folder and Depth properties to decrease the possible search range. The file that you are searching for in your example will probably be at a depth of greater than 1, so change the value to 3.

There may be different versions of the file that you are searching for on a user’s machine. You can use the remaining properties to specify a set of requirements for the file that must be met in order for it to be found, such as minimum version number or minimum file size.

You are searching for the existence of Microsoft Word 2007, which means you need to define the minimum version of the file that you want to find. To search for the correct version of winword.exe, you need to enter 12.0.0.0 as the value for the MinVersion property. This ensures that the user has Microsoft Word 2007 or later installed and not an earlier version.

To use the results of the file search, there must be a name for the results. This name is assigned to a Windows Installer property and is normally used to create a launch condition later. The Property property is where this name is specified.

For our example, enter WORDEXISTS as the value for the Property property. If the file search is successful, then the full path to the found file will be assigned to this Windows Installer property; otherwise, it will be left blank. At this point, the Properties window should look like the window shown in Figure 34-13.

![](bbox=[0.69, 0.64, 0.93, 0.85])

# Creating a Launch Condition

A file search alone is pretty useless. The second step of the process of ensuring that the user has Microsoft Word 2007 installed is creating a launch condition that uses the results of the file search.