
## GETTING STARTED WITH MICROSOFT VISUAL STUDIO 2008

**In this appendix, you will learn:**

- Prepare to write an application using Microsoft Visual Studio 2008
- Write, compile, and execute a program

## PREPARING TO WRITE AN APPLICATION USING MICROSOFT VISUAL STUDIO 2008

The C++ applications you create using this book are console applications. Console applications are executed at the command line in the console window, and typically are designed without a graphical user interface. They are compiled into a stand-alone executable file. Writing console applications is a good way to learn new programming techniques without having to be concerned with the details of a graphical user interface.

### To start writing a Visual Studio 2008 application:

- 1. Open Microsoft Visual Studio. Usually, you can do this by clicking Start, All Programs, Microsoft Visual Studio 2008, and Microsoft Visual Studio 2008. Alternatively, after you click Start, Microsoft Visual Studio 2008 might appear in the startup menu. Another possibility is that your computer has a desktop icon for Microsoft Visual C++ that you can double-click to open.

- 2. Examine the Microsoft Development Environment that appears on your monitor. It should look similar to Figure A-1. The environment contains many elements with which you probably are familiar. For example, a title bar appears at the top edge of the window containing the title Start Page. Visual C++ Express Edition, and Minimize, Restore, and Close buttons in the upper-right corner. The horizontal menu near the top of the window contains familiar options including File, Edit, View, and so on.

![](img/931ae0131a3043a96531f0f62c6ccd8c_755_0.png)

Figure A-1 The Microsoft Development Environment

- 3. From the main menu, select File, New, Project as in Figure A-2. In the New Project Window that appears (see Figure A-3), click CLR in the Project Types window. In the Templates pane at the top right, click the CLR Console Application icon. At the bottom of the window, in the Name box, type a name for your application, for example, FirstProgram, and select a location where the project will be stored. (The Solution Name will automatically be entered for you to match the Project Name.) You can store your project on a hard drive, network drive, or Zip disk, but do not store it on a diskette. Even the smallest Visual Studio C++ programs generate so many files that they immediately fill a floppy disk. Click OK.

30 The figures in this appendix show the default settings for Visual C++. If you are using another screen resolution, some screens will be very similar.

![](img/931ae0131a3043a96531f0f62c6ccd8c_756_0.png)

Figure A-2 Selecting a new project

![](img/931ae0131a3043a96531f0f62c6ccd8c_757_0.png)

Figure A-3 The New Project Window

- 4. The FirstProgram for the name you used to name your project in Step 3) appears as shown in Figure A-4: the project name appears in the title bar, the familiar File, Edit, View menu appears. On the left side, the Solution Explorer lists all the files associated with this project. The right side of the window contains the editor—an area similar to a word processor in which you type your program code. A program appears here, already written. You will delete most of this program and write your own. At the bottom of the screen pane you see a Code Definition Window—the area in which warning and error messages will appear when you attempt to compile your program.

![](img/931ae0131a3043a96531f0f62c6ccd8c_758_0.png)

Figure A-4 The FirstProgram window

## WRITING, COMPILING, AND EXECUTING A PROGRAM

To write, compile, and execute an application:

- 1. In the editor portion of the FirstProgram screen, delete all the automatically-generated code, except the preprocessor directive #include "stdafx.h". Below that directive, enter the following code.

```cpp
#include <iostream>
using namespace std;
int main()
{
    cout << "Hello World!";
    return 0;
}
```

> 39 You can place the #include <iostream> directive within the stdafx.h file instead of within your program. Do this now only if you are comfortable adding the statement to the existing file.

- 2. From the main menu, select Debug, then Start Without Debugging, or alternatively, press Ctrl + F5 on the keyboard. If a dialog box appears with the message: This project is out of date. Would you like to rebuild it? click Yes. If there are no compiler errors, an output screen appears as in Figure A-5. The message "Hello World!" displays, followed immediately by "Press any key to continue ...". Press any keyboard key and the output window closes.

![](img/931ae0131a3043a96531f0f62c6ccd8c_759_0.png)

Figure A-5 Output of FirstProgram

- 3. If your program did not produce the output shown in Figure A-5, then you must examine the code for syntax errors. Make sure your program exactly matches the program in Step 1, including all capitalization and punctuation, and try selecting **Debug** and **Start Without Debugging** again. Even if your program did execute, purposefully introduce an error by removing the semicolon at the end of the `cout` statement. Then choose **Debug** and **Start Without Debugging** again. A dialog box asks if you would like to build the program. Click **Yes**. Another dialog box indicates that the program contains errors and asks if you would like to run the last successful build. Click **No**.

- 4. Examine the Output window at the bottom of the screen, as shown in Figure A-6. The error message indicates the location of the file containing the error, and, in parentheses, the line number where the error was detected. An error number appears, followed by “syntax error” and a brief description of the error–in this case, “missing ; before return”. When you double-click the error message, the insertion point on the editor portion of the screen is repositioned to the approximate location of the error. In this example, the insertion point moves to the line containing `return`. Even though the actual error is the missing semicolon in the previous line, the compiler does not “miss” the semicolon until the `return` statement is encountered. Frequently, a C++ error will be discovered close to, but not in the exact location where you need to make a correction.

![](img/931ae0131a3043a96531f0f62c6ccd8c_759_1.png)

Figure A-6 Error message generated by missing semicolon

> One mistake can generate many error messages. Correct the errors in order, as one correction may eliminate several error messages. Note also that the error messages will not always be helpful and the compiler will not always be able to identify the cause of the error correctly. “Help” will sometimes provide additional insight into the problem. Place the cursor on the line with the error message and press F1 to get context-sensitive help.

- 5. Retype the missing semicolon at the end of the `cout` statement, and choose **Debug**, and **Start Without Debugging** again. This time the program executes successfully. If necessary, click **Yes** to build the file.

- 6. To exit Visual Studio, choose the **File** menu, then choose **Exit**. Alternatively, you can click the **Close** button. If you have not saved the most recent changes you made in the editor, you will be prompted to save the files; usually you want to choose **Yes**.

## GETTING STARTED WITH OTHER C++ COMPILERS

In this appendix, you will:

- Write an application in Visual Studio 2005
- Write an application in Visual Studio 6.0
- Write an application using Unix and Linux systems
- Write an application using a Standard C++ compiler

## WRITING AN APPLICATION USING MICROSOFT VISUAL STUDIO 2005

Writing a C++ program in Microsoft Visual Studio 2005 is similar to using Microsoft Visual Studio 2008.

### To start writing a Visual Studio 2005 application:

- 1. Open Microsoft Visual Studio 2005. Usually, you can do this by clicking Start, pointing to All Programs then Microsoft Visual Studio 2005, and then clicking Microsoft Visual Studio 2005. Alternatively, after you click Start, Microsoft Visual Studio 2005 might appear in the Start menu. Another possibility is that your computer has a desktop icon for Microsoft Visual Studio 2005 that you can double-click to open.

- 2. Examine the Microsoft Development Environment that appears on your screen. It should look similar to Figure B-1. The environment contains many elements with which you probably are familiar. For example, a title bar appears at the top edge of the window, containing the title Microsoft Development Environment and Minimize, Restore, and Close buttons in the upper-right corner. The horizontal menu bar near the top of the window contains familiar options including File, Edit, View, and so on.

![](img/931ae0131a3043a96531f0f62c6ccd8c_761_0.png)

Figure B-1 The Microsoft Development Environment

- 3. Click File on the menu bar, point to New and then to Project. (Alternatively, press Ctrl + Shift + N on the keyboard, or click the New Project button on the toolbar.) The New Project window appears as shown in Figure B-2. In the Project Types pane, at the left, if the Visual C++ menu is not expanded, you can click the + to the left of Visual C++. In the Templates pane at the right, click the Console Application icon. At the bottom of the window, in the Name text box, type a name for your application (for example, FirstProgram)
