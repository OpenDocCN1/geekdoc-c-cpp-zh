```
```c
plugin_t PLUGIN = {
  IDP_INTERFACE_VERSION,
  PLUGIN_PROC | PLUGIN_HIDE | PLUGIN_MOD,  // plugin flags
  init,               // initialize
  term,               // terminate, this pointer may be NULL.
  run,                // invoke plugin
  comment,            // long comment about the plugin
  help,               // multiline help about the plugin
  wanted_name,        // the preferred short name of the plugin
  wanted_hotkey       // the preferred hotkey to run the plugin
};
```
```

The plug-in's init function verifies that the current processor is the x86 processor and then hooks processor notifications. In the callback hook function, the plug-in processes the custom out notification to recognize the leave instruction and generates an alternative output line. For two operand instructions, the hook function temporarily saves the operands associated with the current command, before swapping them within the command just prior to invoking the x86 processor's out function to handle all of the details of printing the line. Upon return, the command's operands are swapped back to their original order. Finally, the plug-in's flags specify that the plug-in should be loaded when a processor is loaded, should not be listed on the Edit Plugins menu, and modifies the database. The following output shows the effects of the customizations performed by the plug-in:

```
```
.text:00401350     push    ebp
.text:00401351     mov     400000h, edx
.text:00401356     mov     esp, ebp
.text:00401358     mov     offset unk_402060, eax
.text:0040135D     sub     0Ch, esp
.text:00401360     mov     edx, [esp+8]
.text:00401364     mov     eax, [esp+4]
.text:00401368     mov     offset unk_402060, [esp]
.text:0040136f     call    sub_401320
.text:00401374     cya
.text:00401375     retn
```
```

You can observe the plug-in's effects by noting that constants appear as the first operand in four instructions and that the cya instruction is used in place of the leave instruction.

In Chapter 21, we will look at using a custom processor plug-in to aid in the analysis of certain types of obfuscated binaries.

# ## Processor Module Architecture

As you set about designing processor modules, one of the things you will need to consider is whether the processor will be closely coupled with a specific loader or can be decoupled from all loaders. For example, consider the x86 processor module. This module makes no assumptions about the type of