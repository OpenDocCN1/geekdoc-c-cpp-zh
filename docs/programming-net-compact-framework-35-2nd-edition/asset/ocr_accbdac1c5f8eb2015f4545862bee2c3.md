```
//---------------------------------
public static bool
FindClose (IntPtr hFF)
{
    return (VD_FindClose(hFF) == WIN32_TRUE);
} // FindClose
} // class
```

# 3.7 Communicating between Native and Managed Code

P/Invoke supports one-way function calls, from managed code to native code. This is different from the support found in the .NET Framework, where callback functions are supported (see the upcoming section, Comparing P/Invoke Support, for more details). In this section, we cover the available mechanisms you can use for communicating the other way— from native code to managed code.

# 3.7.1 The MessageWindow Class

The .NET Compact Framework team recognized the need for native code to call managed code. To address this need, the team added the MessageWindow class to the .NET Compact Framework. Incidentally, this is one of only five classes included in the .NET Compact Framework but not in the desktop .NET Framework.

If you are relatively new to the Win32 development environment, read the sidebar on MessageWindow for some background information related to the use of MessageWindow when communicating between native and managed code.

**MessageWindow as a Win32-Style Class**

Win32 programmers do not write code that handles events. Rather, they write window procedures, one for each window, that process messages. Whenever a user does something such as clicking the mouse or pressing a key, a message is generated and, usually, placed in a queue. These are not MSMQ messages, and they are not placed in an MSMQ queue; this is a separate system message queue that is as old as Windows Version 1.01 on the desktop.