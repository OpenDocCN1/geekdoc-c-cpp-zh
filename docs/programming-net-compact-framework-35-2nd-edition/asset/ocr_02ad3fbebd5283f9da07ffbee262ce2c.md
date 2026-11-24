```
ref cbOutput,
ref ipOutput,
0, 0);

// Calculate output length (count of characters).
int chCOut = (cbOutput / 2) - 1;

// Convert return value to a string.
string strOut = 
    Marshal.PtrToStringUni(ipOutput, chCOut);

// Free memory allocated by caller
Marshal.FreeHGlobal(ipOutput);

// Display resulting string.
MessageBox.Show(strOutput, "CallDeviceDll");
} // cmdInvoke_Click
```

# 9.5 Conclusion

In this chapter, we looked at using RAPI from managed code. When a connection has been established through ActiveSync, RAPI lets a Windows desktop program connect to and control a Windows CE device. In addition to accessing a device’s object store, RAPI also lets you start programs running and load Win32 DLLs. RAPI’s various features allow desktop-side code to connect to and manage a Windows CE device while the device is in its home port—its docking cradle.

The next chapter begins the final section of this book, which covers the creation of graphical output from a .NET Compact Framework program. Your need for creating graphical output depends on the type of programming you expect to do. Some programmers rely on existing controls to display information to the user, so they have little need for graphical output. Other programmers want to take full control of the visual display provided by their programs and create custom controls, custom graphical output, and hard-copy output. This second group of programmers is going to find helpful hints in the next section, starting with Chapter 11, Creating Graphical Output, which provides the basics for creating graphical output in a .NET Compact Framework program.