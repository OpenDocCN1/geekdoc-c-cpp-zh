```
```
def PLUGIN_ENTRY():
    return idabook_plugin_t()
```
```

*Listing 17-4: A minimal Python plug-in*

Installation of the plug-in script is accomplished by copying the script to <IDADIR>/plugins.

The same plug-in written in IDC appears in Listing 17-5. Since IDC does not define a plug-in-related base class, our obligation is to create a class that defines all the elements expected of a plug-in, ensuring that we name each element properly.

```
```c
#include <idc.idc>

class idabook_plugin_t {

    idabook_plugin_t() {
        this.flags = 0;
        this.wanted_name = "IdaBook IDC Plugin";
        this.wanted_hotkey = "Alt-9";
        this.comment = "IdaBook IDC Plugin";
        this.help = "Something helpful";
    }

    init() {
        Message("IdaBook plugin init called.\n");
        return PLUGIN_OK;
    }

    term() {
        Message("IdaBook plugin term called.\n");
    }

    run(arg) {
        Warning("IdaBook plugin run(%d) called.\n", arg);
    }

    static PLUGIN_ENTRY() {
        return idabook_plugin_t();
    }
}
```
```

*Listing 17-5: A minimal IDC plug-in*

As with the Python example, the PLUGIN_ENTRY function serves to create and return an instance of our plug-in class. Installation, once again, involves copying the .idc file to <IDADIR>/plugins.