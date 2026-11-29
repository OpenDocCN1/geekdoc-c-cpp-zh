```
} func_list;

extern _Bool func_lookup(func_list * , char *);

/*
 * Use the name of the function to control whether debugging is
 * switched on/off.  lookup is only called the first time this code
 * is executed, thereafter the value f_1->enabled can be used.
 */
#define D_func_trace(func_name, code) \
    if (static func_list * f_1 = NULL; \
        (f_1 ? f_1->enabled : lookup(&f_1, func_name)) \
    ) (code)
```

```
#include <stdio.h>

#include "flookup.h"

/*
 * A fixed list of functions and their debug mode.
 * We could be more clever and make this a list which
 * could be added to as a program executes.
 */
/* */
static struct {
    char *func_name;
    _Bool enabled;
    func_list *traces_seen;
} lookup_table[] = {
    { "abc", true, NULL,
      NULL, false, NULL
    };
};
_Bool func_lookup(func_list *f_list, char *f_name)
{
    /*
     * Loop through lookup_table looking for a match against f_name.
     * If a match is found, add f_list to the traces_seen list and
     * return the value of enabled for that entry.
     */
    ...
}
void change_enabled_setting(char *f_name, _Bool new_enabled)
{
    /*
     * Loop through lookup_table looking for a match against f_name.
     * If a match is found, loop over its traces_seen list setting
     * the enabled fling to new_enabled.
     */
    ...
    /* This function can switch on/off the debugging output from
     * any registered function.
     */
}
```

811 This name is encoded as if the implicit declaration had been written in the source character set and then translated into the execution character set as indicated in translation phase 5.

# Commentary

Having the name appearing as if in translation phase 5 avoids any potential issues caused by macro names