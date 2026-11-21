![](bbox=[0.015, 0.105, 0.775, 0.305])

Figure 1-23 Contents of the C#/Chapter01/Hello/Hello folder

» Use Windows Explorer to view the contents of the Hello folders within the Chapter.01 folder. In Vista, click Start, All Programs, Accessories, and Windows Explorer. Then, in the left panel, select Desktop and Computer. The remaining navigation steps are the same as using Computer from the desktop in the last bullet.

The innermost Hello folder contains a bin folder, an obj folder, a Properties folder, and additional files. If you explore further, you will find that the bin folder contains Debug and Release folders, which include additional files. Using the Visual Studio editor to compile your programs creates a lot of overhead. These additional files become important as you create more sophisticated C# projects. For now, while you learn C# syntax, using the command line to compile programs is simpler.

> » NOTE If you are using a version of Visual Studio other than 2008 Express, your folder configuration might be slightly different.

> » NOTE If you followed the earlier instructions on compiling a program from the command line, and you used the same folder when using the IDE, you will see the additional Hello.exe and Hello.exe files in your folder. These files will have an earlier time stamp than the files you just created. If you were to execute a new program from within Visual Studio without saving and executing it from the command line first, you would not see these two additional files.

# DECIDING WHICH METHOD TO USE

When you write, compile, and execute a C# program, you can use either the command line or the Visual Studio IDE. You would never need to use both. You might prefer using an editor with which you are already familiar (such as Notepad) and compiling from the command line because only two files are generated, saving disk space.

On the other hand, the IDE provides many useful features, such as automatic statement completion. For example, if you type System and a dot, then a list of choices is displayed, and you can click Console instead of typing it. Similarly, after the dot that follows Console, a list of choices is displayed from which you can select Out. Additionally, in the IDE, words are displayed using different colors based on their category; for example, one color is used for C#-reserved words and a different color for literal strings. It is also easier to correct many errors using the IDE. When compiler errors or warnings are issued, you can double-click the message, and the cursor jumps to the location in the code where the error was detected.