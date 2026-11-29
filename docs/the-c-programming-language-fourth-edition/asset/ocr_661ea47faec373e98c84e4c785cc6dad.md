# 6.3.2 Declaring Multiple Names

It is possible to declare several names in a single declaration. The declaration simply contains a list of comma-separated declarators. For example, we can declare two integers like this: int x, y;

```
// int x; int y;
```

# Section 6.3.2

# Declaring Multiple Names

Operators apply to individual names only – and not to any subsequent names in the same declaration. For example:

```
int* p, y;
```

```
// int* p; int y;
```

NOT int* y;

```
int x, *q; // int x; int* q;
```

```
int v[10], *pv; // int v[10]; int* pv;
```

Such declarations with multiple names and nontrivial declarators make a program harder to read and should be avoided.

# 6.3.3 Names

A name (identifier) consists of a sequence of letters and digits. The first character must be a letter.

The underscore character, _, is considered a letter. C++ imposes no limit on the number of characters in a name. However, some parts of an implementation are not under the control of the compiler writer (in particular, the linker), and those parts, unfortunately, sometimes do impose