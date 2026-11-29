```
0,
0,
NULL);

return TRUE; // return TRUE unless you set the focus to a
control

FALSE // EXCEPTION: OCX Property Pages should return
FALSE
}
```

The default action and return code are both provided by the MFC ClassWizard for you, so the only thing you need to add is the AfxBeginThread() function. You'll need to define the pThread variable in the public section of the NewThreadDlg.H header file as shown here.

```
CWinThread *pThread; // New thread pointer.
```

There are six arguments you pass to AfxBeginThread(). The following list describes each argument and what you'd use it for.

+   - **Function name** The first argument is the name of the worker thread function, which can't be a member of the current class. (We'll see how this works in a moment.)
+   - **Function parameter** The second argument is a parameter that you can pass to the worker thread function. It's of type LPVOID, so you'll need to typecast it within the worker thread to the desired variable type. Many thread writers use this parameter to pass a BOOL that tells the worker thread to terminate. However, you can use the parameter for any purpose and could even pass multiple parameters in the form of a structure.
+   - **Thread priority** This is the default thread priority. It's actually a relative measure of the thread's priority when compared to the parent, not an absolute priority level. The example code shows the worker thread starting at a priority level one point below the parent thread. A value of THREAD_PRIORITY_NORMAL would start the thread at the same priority as the parent.
+   - **Stack size** Providing a value of 0 means that you want to use the default stack size, which is 1 MB maximum in most cases. Windows doesn't actually allocate 1 MB of stack space, it allocates only what the application actually needs. The only time you'd want to specify a stack size is if you wanted to ensure that recursive code or other code elements didn't overflow the stack. Obviously, you'd also need to provide a value here in those rare situations when a thread might need more than 1 MB of stack space.
+   - **Creation flags** At present, there are only two creation flags. A value of 0 tells Windows to start the thread immediately. You can also supply a value of CREATE_SUSPENDED, which means that you'd have to resume the thread before it would run the first time. The Suspend() method will allow you to stop a thread after it's created, while the Resume() method will start it, so you still have control over the thread later using the thread object pointer. This is one of the reasons we saved the thread object pointer as a public variable.
+   - **Security** Providing a NULL value for this argument starts the thread with the same security attributes as the parent thread. You'd need to provide a pointer to a SECURITY_ATTRIBUTES structure if you wanted to change any of the thread's security levels. We'll look at the SECURITY_ATTRIBUTES structure in Chapters 21 and 22 of the book.

Now that we have a thread, we'll need to do some synchronization to ensure the UI thread doesn't try to end before the worker thread does. That means adding some code to the