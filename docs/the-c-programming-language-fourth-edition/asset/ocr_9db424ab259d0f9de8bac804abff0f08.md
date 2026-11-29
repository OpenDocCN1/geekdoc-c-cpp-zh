```
imbue_event,
copyfmt_event
};
using event_callback = void (*)(event, ios_base&, int index); 38.4.5
```

# Formatting

The format of stream I/O is controlled by a combination of object type, stream state (§38.4.4), format state (§38.4.5.1), locale information (Chapter 39), and explicit operations (e.g., manipulators; §38.4.5.2).

# 38.4.5.1 Formatting State

In <ios>, the standard library defines a set of formatting constants of an implementation-defined bitmask type fmtflags as members of class ios_base:

# ios_base Formatting fmtflags Constants (§iso.27.5.3.1.2)

+   - **boolalpha**: Use symbolic representation of true and false
+   - **dec**: Integer base is 10
+   - **hex**: Integer base is 16
+   - **oct**: Integer base is 8