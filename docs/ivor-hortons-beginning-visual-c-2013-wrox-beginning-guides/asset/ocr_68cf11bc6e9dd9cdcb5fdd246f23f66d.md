```
int _tmain(int argc, _TCHAR* argv[])
{
	std::cout << "Hello world!\n";
	return 0;
}
```

The new lines you should add are shown in bold; the others are generated for you. To introduce each new line, place the cursor at the end of the text on the preceding line and press Enter to create an empty line in which you can type the new code. Make sure it is exactly as shown in the preceding example; otherwise the program may not compile.

The first new line is an #include directive that adds the contents of one of the standard library files to the Ex1_01.cpp source file. The iostream library defines facilities for basic I/O operations, and the one you are using in the second line that you added writes output to the command line. std::cout is the name of the standard output stream, and you write the string "Hello world!\n" to std::cout in the second addition statement. Whatever appears between the pair of double-quote characters is written to the command line.

# Building the Solution

To build the solution, press F7 or select the Build ➤ Build Solution menu item. Alternatively, you can click the toolbar button corresponding to this menu item. The toolbar buttons for the Build menu may not be displayed, but you can fix this by right-clicking in the toolbar area and selecting the Build toolbar from those in the list. The program should compile successfully. If there are errors, it may be that you created them while entering the new code, so check the two new lines very carefully.

# Files Created by Building a Console Application

After the example has been built without error, take a look in the project folder by using Windows Explorer. You’ll see a new subfolder to the solution folder Ex1_01 called Debug. This is the folder Ex1_01\Debug, not the folder Ex1_01\Ex1_01\Debug. This folder contains the output of the build you just performed. Notice that this folder contains three files.

The .exe file is your program in executable form. You don’t need to know much about what’s in the other files. In case you’re curious, the .ilk file is used by the linker when you build your project. It enables the linker to incrementally link object files produced from modified source code into the existing .exe file. This avoids the need to relink everything each time you change the program. The .pdb file contains debugging information that is used when you execute the program in debug mode. In this mode, you can dynamically inspect information generated during program execution.

There’s a Debug subdirectory in the Ex1_01 project folder too. This contains a large number of files that were created during the build process, and you can see what kind of information they contain from the Type description in Windows Explorer.

# Debug and Release Versions of Your Program

You can set options for a project through the Project ➤ Ex1_01 Properties menu item. These options determine how your source code is processed during the compile and link stages. The set of options