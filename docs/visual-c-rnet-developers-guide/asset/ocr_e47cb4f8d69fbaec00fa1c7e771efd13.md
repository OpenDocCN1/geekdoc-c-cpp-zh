```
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

# Listing 3-3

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

# Creating a Worker Thread

At this point, you could compile the application and see the effects of a UI thread. Of course, the thread dialog isn't doing anything at this point. That's where the worker thread we'll