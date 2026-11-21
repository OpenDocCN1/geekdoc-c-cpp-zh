You can use the /out compiler option between the csc command and the name of the .cs file to indicate the name of the output file. For example, if you type csc /out:Hello.exe Hello.cs, you create an output file named Hello.exe. By default, the name of the output file is the same as the name of the .cs file. Usually, this is your intention, so most often you omit the /out option. You will learn about other options to the command line in Chapter 3.

# COMPILING AND EXECUTING A PROGRAM USING THE VISUAL STUDIO IDE

Next, you will use the C# compiler environment to compile and execute the same Hello program you ran from the command line.

# To compile and execute the Hello program in the Visual Studio IDE:

+   1. Within the text editor you used to write the Hello program, select the entire program text. In Notepad, for example, you can highlight all the lines of text with your mouse (or press Ctrl+A). Next, copy the text to the Clipboard for temporary storage by clicking Edit on the menu bar and then clicking Copy (or by pressing Ctrl+C). You'll paste the text in a few steps.

+   2. Open Visual Studio. If there is a shortcut icon on your desktop, you can double-click it. Alternatively, in Vista or Windows XP, you can click the Start button and then click All Programs. Then you can click Microsoft Visual C# 2008 Express Edition.

The instructions and screen images in this chapter assume you are using the Express Edition of C#. If you are using the Professional Edition, some screen elements will have minor differences. For example, in the Professional Edition, you open Visual Studio by clicking Microsoft Visual Studio 2008. Also, when you are working in Visual Studio, the title bar looks different.

+   3. On the Start Page, click File on the menu bar, then click New Project, as shown in Figure 1-16.

![](bbox=[0.203, 0.623, 0.483, 0.903])

Figure 1-16 Selecting a new project