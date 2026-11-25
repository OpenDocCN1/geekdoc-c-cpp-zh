+   3. Click the **Environment Variables** button. The Environment Variables dialog opens.

+   4. Choose **Path** and click **Edit**. The Edit System Variable dialog opens.

+   5. In the Variable Value field, add the following to the end of the Path value: ;C:\MinGW\bin (be sure to include the semicolon at the beginning).

+   6. Click **OK** to close each of the dialogs.

The next time you open a new command window, the `g++ --version` command should work in any folder. Switch to different folders to see that it works.

Microsoft Visual Studio also supports C++ programming—the current version of that integrated development environment is Visual Studio 2010. Although the installation of that software is too complicated to cover in detail here, some guidance also is offered in this book for people learning C++ with Visual Studio.

# # Compiling and Linking the Source Code

Before you create your first C++ program later this hour, it’s worthwhile to understand how the process works.

C++ programs begin as source code, which is just text typed into an editor such as Windows WordPad, Gedit, Emacs, or Vi. Although Microsoft Word and other word processors can save files as plain text, you should use a simpler editor for programming because you don’t need all the formatting and presentation capabilities of a word processor. Source code consists of plain text with no special formatting.

The source code files you create for C++ can be given filenames ending with the extensions `.cpp`, `.cxx`, `.cp`, or `.c`. This book names all source code files with the `.cpp` extension, the most common choice of C++ programmers and the default for most compilers. Most C++ compilers don’t care about the extension given to source code, but using `.cpp` consistently helps you identify source code files.

Source code is the human-readable form of a C++ program. It can’t be run until it is compiled and linked.

After your source code is compiled, an object file is produced. This file is turned into an executable program by a linker.

C++ programs are created by linking together one or more object files with one or more libraries. A library is a collection of linkable files that provide useful functions and classes that you can rely on in your programs. A function is a block of code that