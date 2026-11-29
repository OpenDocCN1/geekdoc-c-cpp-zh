# Table 17-1: Visual Studio Plug-in Configuration Values (32-bit)

| Configuration Property Category | Specific Property | Property Value |
| :--- | :--- | :--- |
| General | Output Directory | As desired, often <$SDKDIR>\bin\plugins |
| C/C++ > General | Additional Include Directories | Add <$SDKDIR>\Include |
| C/C++ > Preprocessor | Preprocessor Definitions | Append "__NT__ __IDP__" |
| C/C++ > Code Generation | Runtime Library | Multithreaded (Release) Multithreaded Debug (Debug) (Not the DLL versions)† |
| Linker > General | Output File | Change extension to .plw |
| Linker > General | Additional Library Directories | Add <$SDKDIR>\Lib \x86_win_vc\32‡ |
| Linker > Input | Additional Dependencies | Add ida.lib (from \lib\86_win_vc\32) |
| Linker > Command Line | Additional options | Add /EXPORT:PLUGIN |

* Multithreaded in this case refers to the C++ runtime library itself. IDA just happens to be a single-threaded application that makes use of this library. A single-threaded version of the C++ runtime library does not exist.
† Choosing the DLL versions of the C++ library requires that MSVCR80.DLL be present on the system on which the plug-in will ultimately run. In order to remove this restriction, choose the non-DLL version of the C++ runtime libraries, which produces a statically linked plug-in that is more portable.
‡ Prior to SDK version 6.1, add library directory <$SDKDIR>\Lib vc\w32.

# Installing Plug-ins

In comparison to the build process, plug-in installation is very simple. Installing a plug-in is accomplished by copying the compiled plug-in module to <$IDADIR>/plugins. Note that Windows systems do not allow an executable file that is in use to be overwritten. So to install a plug-in on a Windows system, you must ensure that any previous version of the plug-in has been unloaded from IDA. Depending on the plug-in loading options, a plug-in may be unloaded when a database is closed. However, plug-ins that have the PLUGIN_FIX flag set may require IDA to be shut down entirely before the new plug-in can be copied to <$IDADIR>/plugins.

On Linux and OS X systems, executable files can be overwritten while they are in use, so you do not need to ensure that a plug-in is unloaded before installing a new version of it. However, the new version of the plug-in will not be loaded into IDA until the next time IDA offers a chance to load.

Some IDA plug-ins are distributed in binary format only, while others are distributed in both source and binary format. Installing such plug-ins usually involves finding the proper version of the compiled plug-in for your version of IDA and copying that plug-in to <$IDADIR>/plugins. Make sure that you read