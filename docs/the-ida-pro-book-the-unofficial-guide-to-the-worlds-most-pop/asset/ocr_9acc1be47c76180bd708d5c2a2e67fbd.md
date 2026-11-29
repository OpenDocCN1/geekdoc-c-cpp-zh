```
#include <kernwin.hpp>

// The sample data to be displayed
int data[] = { oxdeadbeef, oxcafebabe, oxfeedface, 0};

// this example expects obj to point to a zero
// terminated array of non-zero integers.
ulong idaapi idabook_sizer(void *obj) {
    int *p = (int*)obj;
    int count = 0;
    while (*(p++) count++;
    return count;
}

/* obj In this example obj is expected to point to an array of integers
 * n indicates which line (1..n) of the display is being formatted.
 * if n is zero, the header line is being requested.
 * buf is a pointer to the output buffer for the formatted data. IDA will
 *   call this with a buffer of size MAXSTR (1024).
 */
char * idaapi idabook_getline(void *obj, ulong n, char *buf) {
    int *p = (int*)obj;
    if (n == 0) { // This is the header case
        qstrncpy(buf, "Value", strlen("Value") + 1);
    } else { // This is the data case
        qsnprintf(buf, 32, "%X0X8.X", p[n - 1]);
    }
    return buf;
}

void idaapi run(int arg) {
    int choice = choose(data, 16, idabook_sizer, idabook_getline,
                        "IDAbook Choose");
    msg("The user's choice was %d\n", choice);
}
```

# Listing 17-2: Example use of the choose function

Activating the plug-in from Listing 17-2 results in the chooser dialog shown in Figure 17-4.

![](bbox=[0.23, 0.75, 0.55, 0.88])

# Figure 17-4: Example of the chooser dialog