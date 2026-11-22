
## 3.4 LIST, SET, AND MAP

Unlike languages such as Python or Java, C does not provide built-in support for data structures like lists, sets, or maps. However, these data structures can be implemented in C using its fundamental building blocks, such as arrays for lists, and structures and pointers for sets and maps. In this chapter, we will explore how to implement and use these data structures in C.

### List

A list is a collection of elements with a specific order. In C, we can use an array to implement a list. Here's an example:

```c
#include <stdio.h>

int main() {
    int list[5] = {1, 2, 3, 4, 5};
    for (int i = 0; i < 5; i++) {
        printf("%d ", list[i]);
    }
    return 0;
}
```

In this example, we declare an array of integers and initialize it with five elements. We then print out each element of the list.

### Set

A set is a collection of unique elements. In C, we can implement a set using an array along with some additional logic to ensure uniqueness. Here's a simple example:

```c
#include <stdio.h>
int main() {
    int set[5] = {1, 2, 3, 4, 5};
    int value = 3;
    int exists = 0;
    for (int i = 0; i < 5; i++) {
        if (set[i] == value) {
            exists = 1;
            break;
        }
    }
    if (exists) {
        printf("%d exists in the set\n", value);
    } else {
        printf("%d does not exist in the set\n", value);
    }
    return 0;
}
```

In this example, we declare an array of integers and initialize it with five elements. We then check if a certain value exists in the set.

### Map

A map, also known as a dictionary or associative array, is a collection of key-value pairs. In C, we can implement a map using an array of structures, where each structure represents a key-value pair. Here's an example:

```c
#include <stdio.h>
#include <string.h>

typedef struct {
    char key[20];
    int value;
} KeyValuePair;

int main() {
    KeyValuePair map[2] = {{"apple", 1}, {"banana", 2}};

    char key[20] = "banana";
    int value = 0;

    for (int i = 0; i < 2; i++) {
        if (strcmp(map[i].key, key) == 0) {
            value = map[i].value;
            break;
        }
    }

    if (value != 0) {
        printf("The value of %s is %d\n", key, value);
    } else {
        printf("%s does not exist in the map\n", key);
    }

    return 0;
}
```

In this example, we declare an array of `KeyValuePair` structures and initialize it with two key-value pairs. We then search for a certain key in the map and print out its value.
Please note that these are simple implementations and may not be efficient for large collections of data. For more efficient implementations, you might want to use a linked list for the list, a hash table for the set, and a binary search tree or hash table for the map. There are also libraries available, such as the GLib library, which provide implementations of these data structures.

### 3.4.1 USAGE OF LIST, SET, AND MAP WITH GLIB

GLib is a utility library that provides support for many data structures that are not natively supported in C, such as lists, sets, and maps. In this chapter, we will explore how to use these data structures in C with GLib, focusing on adding, iterating, finding, updating, and deleting elements.
Before we start, you need to install GLib on your system and include the necessary header files in your program:

```c
#include <glib.h>
#include <glib/gprintf.h>
```

#### List

In GLib, lists are implemented as doubly-linked lists. Here's an example of how to use a `GList`:

```c
// Create a list
GList* list = NULL;
list = g_list_append(list, "Hello");
list = g_list_append(list, "World");

// Iterate over the list
for (GList* iter = list; iter != NULL; iter = iter->next) {
    g_printf("%s ", (char*)iter->data);
}

// Find an element in the list
GList* element = g_list_find_custom(list, "World", (GCompareFunc)g_strcmp0);
if (element != NULL) {
    g_printf("\nFound: %s\n", (char*)element->data);
}

// Update an element in the list
element->data = "GLib";

// Delete an element from the list
list = g_list_remove(list, "Hello");

// Print the updated list
for (GList* iter = list; iter != NULL; iter = iter->next) {
    g_printf("%s ", (char*)iter->data);
}

// Free the list
g_list_free(list);
```

#### Set

GLib does not have a specific set data structure, but it can be easily implemented using a `GHashTable`. Here's an example:

```c
// Create a set
GHashTable* set = g_hash_table_new(g_str_hash, g_str_equal);

// Add elements to the set
g_hash_table_add(set, "Hello");
g_hash_table_add(set, "World");

// Check if an element exists in the set
gboolean exists = g_hash_table_contains(set, "Hello");
g_printf("\nHello %s in the set\n", exists ? "exists" : "does not exist");

// Remove an element from the set
g_hash_table_remove(set, "Hello");

// Check again if the element exists in the set
exists = g_hash_table_contains(set, "Hello");
g_print("Hello %s in the set\n", exists ? "exists" : "does not exist");

// Destroy the set
g_hash_table_destroy(set);
```

#### Map

In GLib, maps are implemented as hash tables. Here's an example of how to use a `GHashTable`:

```c
// Create a map
GHashTable* map = g_hash_table_new(g_str_hash, g_str_equal);

// Insert key-value pairs into the map
g_hash_table_insert(map, "apple", GINT_TO_POINTER(1));
g_hash_table_insert(map, "banana", GINT_TO_POINTER(2));

// Look up the value of a key in the map
int value = GPOINTER_TO_INT(g_hash_table_lookup(map, "banana"));
g_print("\nThe value of banana is %d\n", value);

// Update a value in the map
g_hash_table_insert(map, "banana", GINT_TO_POINTER(3));

// Look up the updated value
value = GPOINTER_TO_INT(g_hash_table_lookup(map, "banana"));
g_print("The updated value of banana is %d\n", value);

// Remove a key-value pair from the map
g_hash_table_remove(map, "apple");

// Check if the key exists in the map
gboolean exists = g_hash_table_contains(map, "apple");
g_print("apple %s in the map\n", exists ? "exists" : "does not exist");

// Destroy the map
g_hash_table_destroy(map);
```

In this example, we create a `GHashTable`, insert two key-value pairs into it, look up the value of a certain key in the map, update a value in the map, remove a key-value pair from the map, check if a key exists in the map, and finally destroy the map.

Please note that GLib uses pointers to store data in these data structures, so you need to be careful with memory management. In these examples, we use strings and integers that are not dynamically allocated, but if you store dynamically allocated data in these data structures, you need to ensure that the data is properly freed when it is no longer needed.

## 3.5 MEASURING EXECUTION TIME AND CLOCK TICKS

Understanding the performance of your program is crucial in software development. It allows you to identify bottlenecks, optimize your code, and ensure that your program runs efficiently. In C, you can measure the execution time and clock ticks of a function using the `clock()` function and the `CLOCKS_PER_SEC` macro provided by the `time.h` library.

### Measuring Execution Time

The `clock()` function returns the processor time consumed by the program, which is the sum of the CPU time spent in user mode and kernel mode. The `CLOCKS_PER_SEC` macro gives the number of clock ticks per second. By dividing the processor time by `CLOCKS_PER_SEC`, you can get the execution time in seconds.

Here's an example of how to measure the execution time of a function:

```c
#include <stdio.h>
#include <time.h>

void some_function() {
    for (long int i = 0; i < 1000000000; i++); // Some time-consuming task
}

int main() {
    clock_t start, end;
    double cpu_time_used;

    start = clock();
    some_function(); // Call the function whose execution time you want to measure
    end = clock();
    cpu_time_used = ((double) (end - start)) / CLOCKS_PER_SEC;
    printf("The function took %f seconds to execute.\n", cpu_time_used);
    return 0;
}
```

In this example, we first get the current processor time before the function call using `clock()`. We then call the function and get the processor time again after the function call. The difference between the end time and the start time gives the processor time consumed by the function. Dividing this by `CLOCKS_PER_SEC` gives the execution time in seconds.
`CLOCKS_PER_SEC` is a macro in C that represents the number of processor clock ticks per second. It is defined in the `time.h` header file.
When you call the `clock()` function in C, it returns the processor time your program has used. This is measured in clock ticks, which are units of time of a constant but system-specific length, with respect to a certain time point. However, to convert this measure to seconds, you need to know how many clock ticks make up one second. That's what `CLOCKS_PER_SEC` gives you. By dividing the number of clock ticks by `CLOCKS_PER_SEC`, you can calculate the processor time used in seconds.
For example, if `clock()` returns 3000 and `CLOCKS_PER_SEC` is 1000, then your program has used 3000 / 1000 = 3 seconds of processor time.
It's important to note that `CLOCKS_PER_SEC` does not change during the execution of a program and is constant across all executions of all programs on the same system. However, it can vary between systems. On most systems, `CLOCKS_PER_SEC` is defined to be 1000000, meaning that the `clock()` function returns the number of microseconds.
Please note that the `clock()` function and the `CLOCKS_PER_SEC` macro measure processor time, not wall clock time. If your program is multithreaded or if other processes are running on your system, the processor time might not correspond to the real time. If you need to
