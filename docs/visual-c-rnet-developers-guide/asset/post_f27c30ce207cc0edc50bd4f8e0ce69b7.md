
- 3. Select the User Interface Features tab. Type **Thread Demonstration** in the Dialog Title field. Clear the About Box option.
- 4. Click Finish. Visual C++ will create the new project for you, then display the main application dialog.
- 5. Remove the Static Text control and add a Button control below the OK and Cancel buttons.
- 6. Change the button ID property to IDC_ADD_THREAD and the Caption property to Add Thread. Your dialog should look like the one shown here:

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_90_0.png)

- 7. Right-click the IDC_ADD_THREAD button and choose Add Event Handler from the context menu. You'll see the Event Handler Wizard.
- 8. Select the BN_CLICKED option in the Message Type field, then click Add and Edit. Visual C++ will add a new procedure for the button to the application.

At this point, the main application dialog is ready to go. All we need to do is add some code to make the Add Thread button functional. Listing 3-1 shows the code you'll need to add.

## Listing 3-1

```
void CThreadsDlg::OnAddThread()
{
    // Begin a new UI thread.
    CWinThread *pThread = AfxBeginThread(
    RUNTIME_CLASS ( CUIThread ) );
}
```

As you can see, this code is extremely simple. All we do is create a new thread based on the CUIThread class. Unfortunately, there's no CUIThread class associated with our application now. That's the next step—creating a new class to hold our thread.

## Creating the CUIThread Class

The first kind of thread we'll create is a UI thread. What this thread will do is display a dialog box when the user clicks on the Add Thread button. The following procedure will show you how to create the class.

- 1. Use the Project | Add Class command to display the Add Class dialog shown here. This dialog helps you to create any kind of new class, but we'll use it to create a new thread for our application, as shown next.

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_91_0.png)

- 2. Select the MFC Class option, as shown in the illustration, and click Open. You'll see the MFC Class Wizard shown next. This dialog box enables you to create any class supported by MFC. Of course, Visual C++ supports myriad other class types.

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_91_1.png)

- 3. Type CUIThread in the Class Name field. (Visual C++ will automatically name the files for the new class CUIThread—you can change this default filename by clicking Change.) The value you provide in the Name field determines the class name throughout the application. It's traditional to preface all class names with a C, although there's no rule that you absolutely have to add the C.

- 4. Choose CWinThread in the Base Class field. The base class determines the initial characteristics of the class. Some classes, like CDialog, require you to provide a Dialog ID as well, but we don't need one in this case.

- 5. Click Finish. Visual C++ will add the CUIThread class to the application.

Even though we've added the CUIThread thread class to the application, the CThreadsDlg class—where we added the OnAddThread() method in the previous section—still can't see it. We need to add an include statement at the beginning of the ThreadsDlg.CPP, like the one shown here:

```
// Add our thread header.
#include "UIThread.h"
```

At this point, you could compile and run the application. If you clicked the Add Thread button, you wouldn't see anything happen with the application itself. However, if you looked at the application with the Process Viewer utility that's supplied with Visual C++, you'd see one additional thread for each time you pressed the Add Thread button. (If you don't see the Process Viewer, you can install it from the Platform SDK.) Figure 3-1 shows what you might see if you clicked Add Thread once. In this case, we have a main thread and one UI thread. (Obviously, there's no dialog associated with the thread class yet, so looking at the results in Microsoft Spy++ will show only the new threads, not any associated controls.)

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_92_0.png)

Figure 3-1: The Process Viewer showing the Threads application ready to create new threads

> **Note**
> The Process Viewer shows that the thread doesn't consume any time in Figure 3-1. That's because the thread isn't doing anything. Once we add a dialog to the thread's **InitInstance()** method, the Process Viewer will show that the thread uses a certain amount of Privileged and User time.

### Adding a Thread Dialog

A UI thread always contains some type of user interface element. There are many ways to create this element, but by far the simplest is to use a standard resource. Therefore, the first thing we'll do in this section is design a new dialog that the CUIThread class can display, using the following procedure:

- 1. Right-click the Dialog folder on the Resource View tab of the Workspace window, then choose Insert Dialog from the context menu. You'll see a new dialog added to the application.
- 2. Change the ID of the dialog to IDD_NEW_THREAD_DIALOG. The dialog is now ready for display, but the CUIThread class needs a dialog class for access purposes. (We won't do a lot with this dialog because it's there for display purposes only.)
- 3. Right-click the new dialog and choose Add Class from the context menu. You'll see an MFC Class Wizard dialog like the one shown here. Notice that the wizard automatically enters some class values for you. For example, Visual C++ has already chosen the CDHtmlDialog class for you in the Base Class field. However, we'll want to use the straight CDialog class for this example.

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_93_0.png)

**Note** In most cases, you'll create a new class for a dialog. About the only time you'd choose to add a dialog to an existing class is if that class natively supports dialogs and doesn't have one assigned to it. For example, if you had previously created a CDialog class derivative and hadn't assigned a dialog to it, you could use this method to do so.

- 4. Select CDialog in the Base Class field. Type **CNewThreadDlg** in the Name field, then click Finish. (Normally, you'd also need to make a choice about adding automation support to the dialog, but it's not required in this case.) Visual C++ will add the new class for you.

It's time to add the new dialog to the CUIThread class. The first thing we'll need to do is add two entries to the UIThread.h file. Then, you'll need to create a variable the class can use to access the dialog. Both of these additions appear in bold type in Listing 3-2.

## Listing 3-2

```
// Include support for the New Thread Dialog
#include "NewThreadDlg.H"

#pragma once

// CUIThread

class CUIThread : public CWinThread
{
    DECLARE_DYNCREATE(CUIThread)

protected:
// protected constructor used by dynamic creation
CUIThread();
virtual ~CUIThread();

public:
virtual BOOL InitInstance();
virtual int ExitInstance();

// New Thread Dialog access
CNewThreadDlg dlgNewThread;

protected:
DECLARE_MESSAGE_MAP()
};
```

The InitInstance() method is what controls the starting point for each new thread that the application will create. We'll simply place the dialog display code in here. Listing 3-3 shows the code you'll need to use in this case.

## Listing 3-3

```
BOOL CUIThread::InitInstance()
{
    // Display the thread dialog.
    m_pMainWnd = dlgNewThread;
    dlgNewThread.DoModal();

    // Returning TRUE will destroy the thread.
    return TRUE;
}
```

All that this code does is assign the dialog as the main window for the thread. This is a very important thing to do, because otherwise you'll only be able to create a single new thread. (Displaying the dialog modally without assigning it as the main window prevents you from going back to the initial dialog and clicking Add Thread.) Once you assign the dialog as the main window for the thread, the code displays it modally. When the user clicks OK, the dialog call returns and the thread returns TRUE. This act destroys the thread.

## Creating a Worker Thread

At this point, you could compile the application and see the effects of a UI thread. Of course, the thread dialog isn't doing anything at this point. That's where the worker thread we'll
