call res->set_string to set the string value of the result. If the user fails to supply a string argument, the function fails and returns the invalid netnode index -1 ●.

We complete the plug-in with the following functions and PLUGIN structure:

```
void idaapi term(void) { } //nothing to do on termination
void idaapi run(int arg) { } //nothing to do and no way to activate
```

```
plugin_t PLUGIN = {
  IDP_INTERFACE_VERSION,
  //This plugin loads at IDA startup, does not get listed on the Edit>Plugins menu
  //and modifies the database
  ● PLUGIN_FIX | PLUGIN_HIDE | PLUGIN_MOD, // plugin flags
  init, // initialize
  term, // terminate this pointer may be NULL.
  run, // invoke plugin
  "", // long comment about the plugin
  "", // multiline help about the plugin
  "", // the preferred short name of the plugin
  "" // the preferred hotkey to run the plugin
};
```

The trick to this plug-in is that it loads on IDA startup (PLUGIN_FIX) and remains hidden from the user because it is not added to the Edit ▶ Plugins menu (PLUGIN_HIDE) ●. The plug-in is kept in memory for all databases, and all of the initialization takes place in the plug-in's init function. As a result, the plug-in has nothing to do in its run method.

Once this plug-in is installed, an IDC programmer may access any named netnode in an IDA database using the netnode's name, as in the following example:

```
auto n, val;
n = CreateNetnode("$ imports"); //no $ idc_array prefix will be added
val = GetArrayElement(AR_STR, n, 0); //get element zero
```

More information for using the SDK to interact with IDC is contained in the expr.lpp header file.

# Plug-in User Interface Options

This book makes no pretense at being a user interface development guide.
However, there are many occasions in which a plug-in will need to interact
with an IDA user to request or display information. In addition to the API's
askxxx functions mentioned in Chapter 16, a few more complex functions
are available for user interaction via the IDA API. For more adventurous
plug-in authors, it is worth remembering that plug-ins developed for GUI
versions of IDA also have full access to the user interface functions that are
available in various GUI libraries (Qt or Windows Native). Through the use
of these functions it is possible to use virtually any type of graphical interface
element within your plug-ins.