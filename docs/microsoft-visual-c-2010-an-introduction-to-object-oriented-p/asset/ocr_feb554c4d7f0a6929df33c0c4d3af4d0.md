![](bbox=[0.3, 0.06, 0.92, 0.19])

Figure 1-9 Error message generated when “public” is mistyped in the ThreeLinesOutput program

The C# compiler issues warnings as well as errors. A warning is less serious than an error; it means that the compiler has determined you have done something unusual, but not illegal. If you have purposely introduced a warning situation to test a program, then you can ignore the warning. Usually, however, you should treat a warning message just as you would an error message and attempt to remedy the situation.

# What to Do When the Program Compiles Successfully

If you receive no error messages after compiling the code, then the program compiled successfully and a file with the same name as the source code—but with an .exe extension—is created and saved in the same folder as the program text file. For example, if ThreeLinesOutput.cs compiles successfully, then a file named ThreeLinesOutput.exe is created.

To run the program from the command line, you simply type the program name—for example, ThreeLinesOutput. You can also type the full filename, ThreeLinesOutput.exe, but it is not necessary to include the extension.

# Compiling Code within the Visual Studio IDE

As an alternative to using the command line, you can compile and write your program within the Visual Studio IDE. This approach has several advantages:

+   - Some of the code you need is already created for you.
+   - The code is displayed in color, so you can more easily identify parts of your program. Reserved words appear in blue, comments in green, and identifiers in black.
+   - If error messages appear when you compile your program, you can double-click an error message and the cursor will move to the line of code that contains the error.
+   - Other debugging tools are available. You will become more familiar with these tools as you develop more sophisticated programs.

Figure 1-10 shows a program written in the editor of the Visual Studio IDE. You can see that the environment looks like a word processor, containing menu options such as File, Edit, and Help, and buttons with icons representing options such as Save, Copy,