# 3.4.1 USAGE OF LIST, SET, AND MAP WITH GLIB

GLib is a utility library that provides support for many data structures that are not natively supported in C, such as lists, sets, and maps. In this chapter, we will explore how to use these data structures in C with GLib, focusing on adding, iterating, finding, updating, and deleting elements.
Before we start, you need to install GLib on your system and include the necessary header files in your program:

```
C:

#include <glib.h>
#include <glib/gprintf.h>
```

# List

In GLib, lists are implemented as doubly-linked lists. Here's an example of how to use a `GList` :

```
C:

// Create a list
GList* list = NULL;
list = g_list_append(list, "Hello");
list = g_list_append(list, "World");

// Iterate over the list
for (GList* iter = list; iter != NULL; iter = iter->next) {
    g_printf("%s ", (char*)iter->data);
}
```