When you use Visual Studio to create a Win32 Console Application for the above program the wizard would insert the following code by default:

# include “stdafx.h”

```
int _tmain (int argc, _TCHAR* argv[])
{
return 0;
}
```

You can delete this code and type your program in its place. If you now compile the program using Ctrl+F5 you would get the following error:

Fatal error C1010:
unexpected end of file while looking for precompiled header. Did you forget to add #include "stdafx.h" to your source?

If you add #include "stdafx.h" at the top of your program then it would compile and run successfully. However, including this file makes the program Visual Studio-centric and would not get compiled with other compilers. This is not good, as the program no longer remains portable. To eliminate this error, you need to make a setting in Visual Studio. To make this setting carry out the following steps:

+   (a) Go to 'Solution Explorer'.
+   (b) Right click on the project name and select 'Properties' from the menu that pops up. On doing so, a dialog box called 'Property Pages' would appear.
+   (c) From the left pane of this dialog first select 'Configuration Properties' followed by 'C/C++'.
+   (d) Select 'Precompiled Headers'.
+   (e) From the right pane of the dialog click on 'Create/Use Precompiled Header'. On doing so in the value for this option a triangle would appear.
+   (f) Click on this triangle and a drop-down list box would appear.
+   (g) From the list box select 'Not using Precompiled Header'.
+   (h) Click on OK button to make the setting effective.

In addition to this, you need to make one more setting. By default Visual Studio believes that your program is a C++ program and not a C program. So by making a setting you need to tell it that your program is a C program and not a C++ program. Carry out the following steps to make this setting:

+   (a) Go to 'Solution Explorer' window.