
![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_46_0.png)

- Select the Console Application option. Note that you can select other application types, such as a Windows application.
- Check the Empty Project option. Notice that when you select the Empty Project option, the wizard automatically disables the MFC and ATL options. Click Finish. The Win32 Console Application Wizard will create the example for you.

## Note

For those of you who are used to the Visual C++ 6.0 way of doing things, you'll notice that you don't see a summary dialog anymore. The new interface makes this feature unnecessary because you can see the entire project at a glance. However, as we progress through the chapter, you'll see that the summary dialog would still be a welcome feature.

You need to perform one more step before this project will be ready to go. It needs to use MFC classes. While you could have added this support as part of the wizard setup, converting DOS applications to Windows use requires less code rewriting if you go this route. Highlight Console in Solution Explorer. The object you select in this window determines the results you obtain when using certain commands. Use the View | Property Pages command to display the Console Property Pages dialog shown here:

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_46_1.png)

Notice that Visual C++ .NET centralizes the settings for your application into a series of hierarchical folders in the same dialog box. Choose the General folder of the dialog. Choose the Use of MFC in a Shared DLL option in the Use of MFC field. Click OK to complete the action.

Now it's time to add some code to our example. The first thing you'll need to do is add a file to the project. Let's look at the process for doing that.

- Use the File | New | File command to open the New File dialog. Choose the Visual C++ folder. You'll see a whole list of file types, including Resource Template File and various graphics files like Icon File.
- Highlight the C++ File option, and then click Open. You'll see a blank C++ source file. We need a C++ source file because we'll be adding classes to the sample code.
- Click Save. Select the correct directory for your source code files. Type Console in the File Name field. (Visual C++ will automatically add the correct extension for you.)
- Click Save. This will add the file to our project directory. If you were using Visual C++ 6, this is where you'd stop. However, when working with Visual C++ .NET, you need to go one step further.
- Right-click Source Files in Solution Explorer and choose Add | Existing Item from the context menu. You'll see an Add Existing Item dialog box.
- Highlight Console.CPP, and then click Open. The file is now part of your project.

Now that you have an empty file to use, it's time to add the code. Listing 2-1 contains the C++ source for our example. Notice that it includes straight C code mixed with the C++ code. I did that on purpose so that you could better see how things work in this environment.

## Listing 2-1

```
#include <afxcoll.h> // Provides access to MFC functions.

class CDrawBox : public CObject
{
public:
    // Draws the box.
    void DoDraw(char* string);
};

void CDrawBox::DoDraw(char* cValue)
{
    size_t iCount; // Loop counter.
    size_t iSpaces; // Amount of spaces to add for string.

    // Draw the top of the box.
    fprintf(stdout, "\311");
    for (iCount = 1; iCount <= 78; iCount++)
    {
        fprintf(stdout, "\315");
    }
    fprintf(stdout, "\273");

// Figure out the center of the string, then display it
// with the box sides.
iSpaces = (80 - strlen(cValue)) / 2;
fprintf(stdout, "\272");
for (iCount = 1; iCount <= iSpaces; iCount++)
{
    fprintf(stdout, " ");
}
fprintf(stdout, "%s", cValue);

// Compensate for odd sized strings, then complete the side.
if ((strlen(cValue) % 2) == 1)
{
    iSpaces--;
}
for (iCount = 1; iCount <= iSpaces; iCount++)
{
    fprintf(stdout, " ");
}
fprintf(stdout, "\272");

// Draw the bottom of the box.
fprintf(stdout, "\310");
for (iCount = 1; iCount <= 78; iCount++)
{
    fprintf(stdout, "\315");
}
fprintf(stdout, "\274\n");
}
```

```
int main(int argc, char** argv)
{
    char*      cName;      // Name of person typed at command line.
    char*      cLocale;    // Program execution location.
    CTime      oMyTime;    // A time object.
    CString    cDate;      // String used to hold time and date.
    CDrawBox   oMyDraw;    // Special text display.

// See if we have enough command line arguments.
if (argc != 2)
{
    fprintf(stderr, "Type the program name followed by your name.\n");
    return 1;
}

// Get the command line arguments.
cLocale = argv[0];
cName = argv[1];

// Get the current time and put it in a string.
oMyTime = CTime::GetCurrentTime();
cDate = oMyTime.Format( "%A, %B %d, %Y" );

// Display everything we've collected.
fprintf(stdout, "Hello %s\n\n", cName);
fprintf(stdout, "Program is executing from:%n%s\n\n", cLocale);
fprintf(stdout, "The date is: %s\n", cDate);

// Use our class to draw a box around some text.
oMyDraw.DoDraw("It's a box!");

return 0;
}
```

> **Tip**
> 
> Some people are confused about how Visual C++ interprets the "" and <> symbols for the #include and #using directives. If you use the quotes form, Visual C++ searches, in order, the current directory, the paths included with the /I compiler switch, and finally the paths included with the INCLUDE environment variable. If you use the angle bracket form, then Visual C++ searches only the paths included with the /I compiler switch and the paths included with the INCLUDE environment variable. Use the angle bracket form when you know the file is part of the Visual C++ library to speed compilation. The quotes form slows compilation slightly because Visual C++ has to search the local directory first.

As you can see, I'm showing you four essential techniques in this example. The first thing they'll notice is that the code checks for the proper number of command line arguments. If they aren't there, it displays an error message to the stderr device and then exits with an error code. You can detect this error code from a DOS batch command, but it doesn't affect Windows at all. Once the code establishes that there are enough command line arguments, it places them in a couple of variables for display later.

Until this point, you could have been looking at any DOS application. Notice that the second thing the code does is get the current time. It uses an MFC call to get the job done. So how do you gain access to MFC functions from within a console application? As you'll see, I included AFXCOLL.H at the beginning of the code. This file contains all of the definitions and class definitions that you'll need to implement a limited number of MFC calls within your console application.

Don't get the idea that you can use MFC calls indiscriminately, though. For example, you can't create a CDialog object and then actually expect to use it. Even if you do manage to get the code to compile, you'll end up with a runtime error or the application will ignore the dialog code altogether.

> **Tip**
> 
> A good rule of thumb when deciding which MFC classes to use is to see if the class works with graphical elements. If it does, there's no chance of you using it within a console application. In addition, you'll find that certain system calls are out of reach and that you'll have to exercise care when it comes to security and disk access. If in doubt, stick with the calls listed in AFXCOLL.H (and any associated header files like AFX.H) to the exclusion of everything else. You can safely use all of the calls within AFXCOLL.H in any console application.

Now that we have some data to display, the code sends it to the stdout device. That's the third technique I wanted to show you. In most cases, stdout will be the display, but you can easily send it elsewhere if so desired. The point is that you use the same formatting as before. For that matter, you could simply use an fprintf() function call in place of the more elaborate fprintf() function call shown in the code.

There's one remaining call in our main() function. We send data to a class called CDrawBox, the fourth technique I wanted to show you. All that this class does is center the text within a text box (using the upper ASCII character set). I designed the box for an 80-character screen, but you can easily change it to accommodate other screen sizes. You've probably seen many DOS applications that do the same thing. The idea here is that we've derived a new class from the MFC CObject class, then used that class within a console application. Likewise, nothing stops you from performing similar tricks with the programs you've created. As I said before, the temptation to add bells and whistles to a DOS application as you move it to Windows certainly is strong. Whether or not an update makes sense depends on how much time you've got for the move and the relative value of the update when viewed within the context of the total application.

Our console application is all ready to go. However, like many of the DOS applications you've written, this one requires a batch file for testing purposes. Listing 2-2 shows the source for the batch file we'll use in this case. All it does is call the program, test for an error value, and then echo a message if the application registered an error.

## Listing 2-2

```
@ECHO OFF
CONSOLE
IF ERRORLEVEL==1 ECHO IT'S BAD
CONSOLE JOHN
IF ERRORLEVEL==1 ECHO IT'S BAD
@ECHO ON
```
