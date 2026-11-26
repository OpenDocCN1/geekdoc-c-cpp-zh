![](bbox=[0.43, 0.11, 0.8, 0.43])

FIGURE 2.5 RGB(217, 75, 154) expressed as a 24-bit binary string.

is used. The same thing also applies to formatting and displaying text. The correct typefaces, colors, and their sizes must be specified by telling the GDI through the device context.

# 2.3 Writing the Simplest Windows Program

Unlike standard C++, a Windows program using C++ is not easy to write because the coding must take into consideration the Windows resources that must be declared and linked with the program. Every Windows program must involve tasks such as declaring, registering, and updating of the resources.

There are hundreds of functions available for use in the MFC. The best way to find out about the functions is to refer to the MSDN, which can be freely accessed from the Microsoft website. Most of the functions are also explained in various other websites, and they can be searched through many Internet search engines. Visual Studio also provides help for writing codes for Windows programming. The help comes in the form of generated codes for linking several files related to Windows resources. Unfortunately, some of these codes take time to get used to as they are very long and not easy to understand. Furthermore, the codes may confuse and distract a user from writing the actual codes for the application.

A window can be created from several MFC classes. Among the common means is the CFrameWnd class, which will be discussed throughout this book. CFrameWnd provides an empty window that requires the prototype file afxwin.h. This prototype file needs to be included in the application because it has all the function and macro declarations with regard to the use of the main window.