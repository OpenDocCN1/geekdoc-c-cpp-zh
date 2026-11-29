
## help
This member is a pointer to a character string that serves as a multiline help string. It is not used directly by IDA and can safely be set to NULL.

## wanted_name
This member is a pointer to a character string that holds the name of the plug-in. When a plug-in is loaded, this string is added to the Edit > Plugins menu as a means of activating the plug-in. There is no requirement for the name to be unique among loaded plug-ins, though it is difficult to determine which of two identically named plug-ins will be activated when the name is selected from the menu.

## wanted_hotkey
This member is a pointer to a character string that holds the name of the hotkey (such as "Alt-F8") that IDA will attempt to associate with the plug-in. Here again, there is no need for this value to be unique among loaded plug-ins; however, if the value is not unique, the hotkey will be associated with the last plug-in to request it. "Configuring Plug-ins" on page 330 discusses how users may override the wanted_hotkey value.

An example of initializing a plugin_t object is shown here:

```cpp
int idaapi idabook_plugin_init(void);
void idaapi idabook_plugin_term(void);
void idaapi idabook_plugin_run(int arg);

char idabook_comment[] = "This is an example of a plugin";
char idabook_name[] = "Idabook";
char idabook_hotkey[] = "Alt-F8";

plugin_t PLUGIN = {
  IDP_INTERFACE_VERSION, 0, idabook_plugin_init, idabook_plugin_term,
  idabook_plugin_run, idabook_comment, NULL, idabook_name, idabook_hotkey
};
```

The function pointers included in the plugin_t class allow IDA to locate required functions in your plug-in without requiring you to export those functions or to choose specific names for those functions.

# The Plug-in Life Cycle

A typical IDA session begins with the launch of the IDA application itself and proceeds through loading and analyzing a new binary file or existing database before settling down to wait for user interaction. During this process, there are three distinct points at which IDA offers plug-ins a chance to load:

- A plug-in may load immediately upon IDA startup, regardless of whether a database is being loaded or not. Loading in this manner is controlled by the presence of the PLUGIN_FIX bit in PLUGIN.flags.
- A plug-in may load immediately following a processor module and remain loaded until the processor module is unloaded. Tying a plug-in to a processor module is controlled by the `PLUGIN_PROC` bit in `PLUGIN.flags`.
- In the absence of the flag bits just mentioned, IDA offers plug-ins the opportunity to load each time a database is opened in IDA.

IDA offers plug-ins the opportunity to load by calling `PLUGIN.init`. When called, the init function should determine whether the plug-in is designed to be loaded given the current state of IDA. The meaning of current state varies depending on which of the three preceding situations are applicable when the plug-in is being loaded. Examples of states that a plug-in may be interested in include the input file type (a plug-in may be designed specifically for use with PE files, for example) and the processor type (a plug-in may be designed exclusively for use with x86 binaries).

To indicate its desires to IDA, `PLUGIN.init` must return one of the following values defined in `loader.hpp`.

- **PLUGIN_SKIP** Returning this value signals that the plug-in should not be loaded.
- **PLUGIN_OK** Returning this value instructs IDA to make the plug-in available for use with the current database. IDA loads the plug-in when the user activates the plug-in using a menu action or a hotkey.
- **PLUGIN_KEEP** Returning this value instructs IDA to make the plug-in available for use with the current database and keep the plug-in loaded in memory.

Once a plug-in has been loaded, it may be activated in one of two ways. The most frequent method of activating a plug-in is at the direction of the user in response to a menu selection or hotkey activation. Each time a plug-in is activated in this way, IDA passes control to the plug-in by calling `PLUGIN.run`. An alternate method for plug-in activation is for the plug-in to hook into IDA's event-notification system. In such cases, a plug-in must express interest in one or more types of IDA events and register a callback function to be called by IDA when any event of interest occurs.

When it is time for a plug-in to be unloaded, IDA calls `PLUGIN.term` (assuming it is non-NULL). The circumstances under which a plug-in is unloaded vary according to the bits set in `PLUGIN.flags`. Plug-ins that specify no flag bits are loaded according to the value returned by `PLUGIN.init`. These types of plug-ins are unloaded when the database for which they were loaded is closed.

When a plug-in specifies the `PLUGIN_UNL` flag bit, the plug-in is unloaded after each call to `PLUGIN.run`. Such plug-ins must be reloaded (resulting in a call to `PLUGIN.init`) for each subsequent activation. Plug-ins that specify the `PLUGIN_PROC` flag bit are unloaded when the processor module for which they were loaded is unloaded. Processor modules are unloaded whenever a database is closed. Finally, plug-ins that specify the `PLUGIN_FIX` flag bit are unloaded only when IDA itself terminates.

# Plug-in Initialization

Plug-ins are initialized in two phases. Static initialization of plug-ins takes place at compile time, while dynamic initialization takes place at load time via actions performed within `PLUGIN.init`. As discussed earlier, the `PLUGIN.flags` field, which is initialized at compile time, dictates several behaviors of a plug-in.

When IDA is launched, the `PLUGIN.flags` field of every plug-in in `<IDADIR>/plugins` is examined. At this point, IDA calls `PLUGIN.init` for each plug-in that specifies the `PLUGIN_FIX` flag. `PLUGIN_FIX` plug-ins are loaded before any other IDA module and therefore have the opportunity to be notified of any event that IDA is capable of generating, including notifications generated by loader modules and processor modules. The `PLUGIN.init` function for such plug-ins should generally return either `PLUGIN_OK` or `PLUGIN_KEEP`, because it makes little sense to request it to be loaded at startup only to return `PLUGIN_SKIP` in `PLUGIN.init`.

However, if your plug-in is designed to perform a one-time initialization task at IDA startup, you may consider performing that task in the plug-in's `init` function and returning `PLUGIN_SKIP` to indicate that the plug-in is no longer needed.

Each time a processor module is loaded, IDA samples the `PLUGIN_PROC` flag in every available plug-in and calls `PLUGIN.init` for each plug-in in which `PLUGIN_PROC` is set. The `PLUGIN_PROC` flag allows plug-ins to be created that respond to notifications generated by processor modules and thereby supplement the behavior of those modules. The `PLUGIN.init` function for such modules has access to the global `processor_t` object, `ph`, which may be examined and used to determine whether the plug-in should be skipped or retained. For example, a plug-in designed specifically for use with the MIPS processor module should probably return `PLUGIN_SKIP` if the x86 processor module is being loaded, as shown here:

```cpp
int idaapi mips_init() {
    if (ph->id == PLFM_MIPS) return PLUGIN_SKIP;
    else return PLUGIN_OK;  //or, alternatively PLUGIN_KEEP
}
```

Finally, each time a database is loaded or created, the `PLUGIN.init` function for each plug-in that has not already been loaded is called to determine whether the plug-in should be loaded or not. At this point each plug-in may use any number of criteria to determine whether IDA should retain it or not. Examples of specialized plug-ins include those that offer behavior specific to certain file types (ELF, PE, Mach-O, etc.), processor types, or compiler types.

Regardless of the reason, when a plug-in decides to return `PLUGIN_OK` (or `PLUGIN_KEEP`), the `PLUGIN.init` function should also take care of any one-time initialization actions necessary to ensure that the plug-in is capable of performing properly when it is eventually activated. Any resources that are requested by `PLUGIN.init` should be released in `PLUGIN.term`. A major difference between `PLUGIN_OK` and `PLUGIN_KEEP` is that `PLUGIN_KEEP` prevents a plug-in from being repeatedly loaded and unloaded and thus reduces the need to allocate,
