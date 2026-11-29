
## Table 17-1: Visual Studio Plug-in Configuration Values (32-bit)

| Configuration Property Category | Specific Property | Property Value |
| :--- | :--- | :--- |
| General | Output Directory | As desired, often <$SDKDIR>\bin\plugins |
| C/C++ > General | Additional Include Directories | Add <$SDKDIR>\Include |
| C/C++ > Preprocessor | Preprocessor Definitions | Append "__NT__ __IDP__" |
| C/C++ > Code Generation | Runtime Library | Multithreaded (Release), Multithreaded Debug (Debug) (Not the DLL versions)† |
| Linker > General | Output File | Change extension to .plw |
| Linker > General | Additional Library Directories | Add <$SDKDIR>\Lib\x86_win_vc\32‡ |
| Linker > Input | Additional Dependencies | Add ida.lib (from \lib\x86_win_vc\32) |
| Linker > Command Line | Additional options | Add /EXPORT:PLUGIN |

* Multithreaded in this case refers to the C++ runtime library itself. IDA just happens to be a single-threaded application that makes use of this library. A single-threaded version of the C++ runtime library does not exist.

† Choosing the DLL versions of the C++ library requires that MSVCR80.DLL be present on the system on which the plug-in will ultimately run. In order to remove this restriction, choose the non-DLL version of the C++ runtime libraries, which produces a statically linked plug-in that is more portable.

‡ Prior to SDK version 6.1, add library directory <$SDKDIR>\Lib\vc\w32.

## Installing Plug-ins

In comparison to the build process, plug-in installation is very simple. Installing a plug-in is accomplished by copying the compiled plug-in module to <$IDADIR>/plugins. Note that Windows systems do not allow an executable file that is in use to be overwritten. So to install a plug-in on a Windows system, you must ensure that any previous version of the plug-in has been unloaded from IDA. Depending on the plug-in loading options, a plug-in may be unloaded when a database is closed. However, plug-ins that have the PLUGIN_FIX flag set may require IDA to be shut down entirely before the new plug-in can be copied to <$IDADIR>/plugins.

On Linux and OS X systems, executable files can be overwritten while they are in use, so you do not need to ensure that a plug-in is unloaded before installing a new version of it. However, the new version of the plug-in will not be loaded into IDA until the next time IDA offers a chance to load.

Some IDA plug-ins are distributed in binary format only, while others are distributed in both source and binary format. Installing such plug-ins usually involves finding the proper version of the compiled plug-in for your version of IDA and copying that plug-in to <$IDADIR>/plugins. Make sure that you read the documentation (if any!) that accompanies any plug-in that you wish to install, because some plug-ins require the installation of additional components in order to function properly.

## Configuring Plug-ins

IDA provides a limited ability to configure plug-ins via settings in *<IDADIR>/plugins/plugins.cfg*. Settings in *plugins.cfg* can be used to specify the following information about a plug-in:

- An alternate menu description for the plug-in. This value overrides the plug-in's wanted_name data member.
- A nonstandard location or file extension for the plug-in. By default IDA searches for plug-ins in <IDADIR>/plugins and expects plug-ins to have a default, platform-specific file extension.
- An alternate or additional hotkey used to activate the plug-in. This value overrides the plug-in's wanted_hotkey data member.
- An integer value to be passed to the plug-in's PLUGIN.run function each time the plug-in is activated.
- An optional DEBUG flag for use with debugger plug-ins. Debugger plug-ins are discussed in Chapter 24.

The syntax of a valid plug-in configuration line is described in *plugins.cfg*. A few examples of plug-in configuration lines are shown here:

```
    ; Semicolons introduce comments. A plug-in configuration line consists
    ; of three required components and two optional components
    ; plugin_name plugin_file hotkey [integer run arg] [DEBUG]
    The IDAbook_Plugin idabook_plugin Alt-F2 1
    IDAbook_Plugin_Alt idabook_plugin Alt-F3 2
```

The wanted_name and wanted_hotkey data members for a plug-in are chosen by the plug-in's author and compiled into the plug-in. It is entirely possible that two plug-ins developed by different authors may have identical names or identical hotkey associations. Within *plugins.cfg*, the plugin_name field specifies the text (which overrides PLUGIN.wanted_name) to be added to the Edit ▶ Plugins menu. It is possible to assign several names—and therefore several menu items—to a single plug-in. Underscore characters in the plugin_name field are replaced with space characters before the name is added to the Edit ▶ Plugins menu.

The plugin_file field specifies the name of the compiled plug-in module file to which the current configuration line applies. If a full path is specified, IDA loads the plug-in from the specified path. If no path is specified, IDA looks for the plug-in in <IDADIR>/plugins. If no file extension is specified, then IDA assumes a default plug-in extension for the current platform. If a file extension is specified, IDA searches for an exact match to the plug-in filename.

The hotkey field specifies the hotkey that should be used to activate the plug-in. This field overrides the value of PLUGIN.wanted_hotkey and can be used to resolve conflicting hotkey assignments when two plug-ins have been built that use the same hotkey for activation. Alternatively, assigning more than one hotkey to a plug-in offers the ability to activate a plug-in in more than one way. In such cases, it is useful to specify unique integer arguments for PLUGIN.run depending on which hotkey was used to activate a plug-in. When you pass different integer values to PLUGIN.run, IDA makes it possible for a plug-in to determine exactly how it was activated. This capability is useful when a plug-in implements more than one behavior and each behavior is selected based on how the plug-in is activated. In the preceding configuration example, IDA passes the integer value 2 to idabook_plugin's PLUGIN.run function whenever the plug-in is activated via the ALT-F3 hotkey sequence.

## Extending IDC

So far we have presented plug-ins designed primarily to manipulate or extract information from a database. In this section, we present an example of extending the capabilities of the IDC scripting language.¹ As mentioned in Chapter 16, IDC is implemented on top of the IDA API, so it should come as no surprise that the API can be used to enhance IDC when the need arises.

In Chapters 15 and 16, you learned that IDC global arrays are actually a somewhat restricted abstraction of netnodes. Recall that in IDC you create global arrays by supplying a name and receiving an array ID in return. Internally your name gets prefixed with the string "$idc_array_", and the array ID that you receive is actually a netnode index value. How could we go about extending IDC in order to enable access to any netnode in an IDA database? We can already access any netnode whose index we happen to know by using the index as the array ID in IDC, so what we need is the ability to access any netnode whose name we happen to know. IDC currently prevents us from doing this because it prepends "$idc_array_" to every netnode name we supply. Enter the SDK and the set_idc_func_ex function.

Defined in *expr.hpp*, set_idc_func_ex may be used to create a new IDC function and map its behavior to C++ implementation. The prototype for set_idc_func_ex is shown here:

```c
typedef error_t (idaapi *idc_func_t)(idc_value_t *argv, idc_value_t *res);
bool set_idc_func_ex(const char *idc_name, idc_func_t idc_impl,
                     const char *args, int extfunc_flags);
```

Note that we have introduced the idc_func_t datatype here in order to simplify the code somewhat. This datatype is not defined within the SDK. The arguments to set_idc_func_ex specify the name of the new IDC function that we are introducing (idc_name), a pointer to the C++ function that implements our new IDC behavior (idc_impl), a null-terminated array of characters that specify the argument types and sequence for the new IDC function (args).

1. Note that there is currently no way to programmatically extend the IDAPython API from within a compiled plug-in.
