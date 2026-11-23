```
if (bByRef)
{
    ShowByteByRef(ref bytVal);
}
else
{
    ShowByteByVal(bytVal);
}
}
//...
// Portion omitted from book text
// ...
}
}
```

# 3.5 Writing Win32 Dynamic Link Libraries

Up to now, we have discussed how to write .NET code that calls Win32 code. But you might need to write a Win32 DLL that you can call using P/Invoke wrappers. The development tools are not the problem as much as the fact that the syntax of the C/C++ functions is a little tricky.

# Installing Native DLLs in Windows CE

Windows CE contains a large number of native DLLs, which you can access from the .NET Compact Framework by using P/Invoke. At times, you will want to call a DLL that is not already part of Windows CE. Whether you want to test a new DLL on a new smart device or test the DLL in the emulator, Visual Studio can help. You can add a native DLL to a .NET Compact Framework project, and Visual Studio then copies the DLL to your smart device (or to the emulator). Here are the steps you follow to make this happen.

Open the Visual Studio Solution Explorer. In the Solution Explorer, summon a pop-up menu with a right-click on the project name. Select the Add | Add Existing Item menu item and then browse the file system for your DLL filename. Visual Studio copies the target DLL to the project directory. When working with a DLL that is changing, we add a post-build entry in the build project to copy the target DLL to the managed code's project directory. You can see an example of this post-build copying by opening the ShowParam.dll project.