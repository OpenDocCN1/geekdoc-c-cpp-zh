Check it against the most recent version of the DLL, which is included with the latest MKD distribution. Wdfkd.dll is stored under WinDDK\BuildNumber\bin. There are actually three versions of wdfkd.dll, one for each supported architecture (amd64, Intel Itanium, or x86). If necessary, overwrite the version that came with the debugger with the most recent version.

# ## 8.11 Using WPP Tracing with a KMDF Driver

WPP tracing works in essentially the same way with a KMDF driver as it does with a WDM driver. However, KMDF provides hundreds of framework-specific tracing messages. To enable KMDF support for WPP, include the following RUN_WPP directive in the project's Sources file:

```
RUN_WPP = $(SOURCES) \
    -km \
    -func:TraceEvents(LEVEL,FLAGS,MSG,...) \
    -gen:-(km-WdfDefault.tpl)+.tmh
```

# ## 8.12 Using WinDbg with Featured Toaster

Featured Toaster doesn't have any known bugs, but WinDbg is still a useful tool to walk through the source and see how the driver works. The walkthrough also demonstrates the basics of how to use WinDbg. The test computer should be running Windows with kernel debugging enabled and be connected to the host computer. For convenience, this section assumes that the COM ports are connected with a null-modem cable. The simplest way to debug is to run a test application that accesses the driver and hits a breakpoint, causing the driver to break into the debugger. KMDF doesn't include a test application for Toaster, but the WDM test application, Toast.exe, works just as well with the KMDF version of the driver. The source code for Toast.exe is located at WinDDK\BuildNumber\src\general\Toaster\exe\toast. Use the same console window and build commands to build Toast.exe as for Featured Toaster. Unlike most projects, the output folder is not a subfolder of the project folder. Copy Toast.exe from the output folder WinDDK\BuildNumber\src\general\Toaster\disk\chk_wxp_x86\i386 to a convenient folder on the test computer.