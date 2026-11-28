# # Including and Excluding Files

Sometimes you have a file that is not being used in your project. You may want to remove it from your project so that you don't keep seeing it in your Solution Explorer. One option is to simply delete the file (right-click on it and choose Delete) but sometimes, you don't actually want to delete the file, just stop it from being included in your solution.

To exclude a file from your project, simply right-click and choose Exclude From Project. When you do this, the file will disappear from your Solution Explorer, but it is not permanently deleted.

You can also add a file back in to your solution. This is also helpful if you create a file outside of Visual Studio and save it in your project directory. To do this, right click on your project (not the solution at the very top) and choose Add > Existing Item.... Browse to find the file you want to add and press Add. The file will now be included in your project.

# # Showing Line Numbers

Being able to see line numbers is very important. A lot of times, when something goes wrong, the error message will tell you what file and line number the problem occurred, but if you have to manually count every line to get down to line 937, that information would be pretty useless.

Visual Studio has a way to turn on the display of line numbers. To do this, on the menu, choose Tools > Options. This opens the Options dialog box:

![](bbox=[0.06, 0.47, 0.95, 0.86])

In the panel on the left, click on the node that is under Text Editor > C#. When you click on this, the panel on the right will show several options. At the bottom under Settings, check the box that says "Line numbers." Once you have done this, you will see line numbers on the left side of your code, as shown below.