In the Output window, you should see messages similar to the following indicating how the program is being compiled:

```
---- Build started: Project: TextHello, Configuration: Debug x86 ----
CopyFilesToOutputDirectory:
TextHello -> C:\Users\John\My Documents\Microsoft Press\Visual CSharp Step By Step\
Chapter 1\TextHello\TextHello\bin\Debug\TextHello.exe
---- Build: 1 succeeded, or up-to-date, 0 failed, 0 skipped ----
```

If you have made some mistakes, they will appear in the Error List window. The following image shows what happens if you forget to type the closing quotation marks after the text Hello World in the WriteLine statement. Notice that a single mistake can sometimes cause multiple compiler errors.

![](bbox=[0.19, 0.3, 0.75, 0.62])

Tip You can double-click an item in the Error List window, and the cursor will be placed on the line that caused the error. You should also notice that Visual Studio displays a wavy red line under any lines of code that will not compile when you enter them.

If you have followed the previous instructions carefully, there should be no errors or warnings, and the program should build successfully.

Tip There is no need to save the file explicitly before building because the Build Solution command automatically saves the file.

An asterisk after the file name in the tab above the Code and Text Editor window indicates that the file has been changed since it was last saved.