Notice that the general calling syntax for this worker thread is the same as before. The big difference is the addition of __declspec(dllexport) to the beginning of the call. This extra code tells the compiler that we want to export the **DoDialog()** function for use outside of the DLL (we'll see the effect of this extra code in a moment).

**Tip** The __declspec() function is a Microsoft-specific extension to Visual C++, which makes the code unportable to other environments. You can get around this problem by using the more common DEF file technique for exporting the function. However, this means maintaining extra code, which the __declspec() function takes care of for you automatically. The only other reason to use a DEF file is if you need to control the ordinal order of the exported functions. Using __declspec() means that you have to reference a DLL function by name rather than ordinal number.

Let's look at the **DoDialog()** function. The first call is to the AFX_MANAGE_STATE() macro, which performs a context switch from the main application to the DLL. This macro ensures that Windows looks for resources within your DLL rather than in the main application. You have to include this macro if you plan to use any MFC calls or local resources like icons or bitmaps in most functions. There are, however, exceptions to the rule. For example, Windows automatically performs a context switch when you call the **InitInstance()** method of a class.

The remaining code is quite simple. The **DoDialog()** function displays a standard message box. After the user closes the message box, the function returns a 0, which terminates the thread.

Compile the DLL. Open the DLLThread.DLL file you'll find in the project Debug or Release folder using Dependency Walker. You should see a mangled form of DoDialog in the exported functions list. Right-click the Exported Functions pane and choose Undecorate C++ Functions from the context menu. Your display should look similar to the one shown in Figure 3-3. If you don't see the exported function, be sure to check your code for errors.

![](bbox=[0.19, 0.56, 0.62, 0.66])

Figure 3-3: The Quick View utility shows a list of exported function names for your DLL.

# Creating the DLLTest Application

It's time to create an application that can use the DLL that we just created. We'll use a dialog-based application that looks very similar to the one that we created earlier in the chapter.

+   1. Create a new MFC Application project with the name DLLTest. You'll see the MFC Application Wizard dialog.
+   2. Select the Application Type tab. Choose the Dialog based option.
+   3. Select the User Interface Features tab. Type **DLL Thread Demonstration** in the Dialog Title field. Clear the About Box option.
+   4. Click Finish. Visual C++ will create the new project for you, then display the main application dialog in the Design window.
+   5. Remove the Static Text control and add a Button control.