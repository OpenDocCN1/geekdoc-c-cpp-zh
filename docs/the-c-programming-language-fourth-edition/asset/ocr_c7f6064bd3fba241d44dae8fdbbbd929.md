```
vector<int> v4{};
```

```
// v4 becomes the empty vector
```

```
string s4 {};
```

```
// s4 becomes ""
```

Most types have a default value. For integral types, the default value is a suitable representation of zero. For pointers, the default value is **nullptr** (§7.2.2). For user-defined types, the default value (if any) is determined by the type’s constructors (§17.3.3).

For user-defined types, there can be a distinction between direct initialization (where implicit conversions are allowed) and copy initialization (where they are not); see §16.2.6.

Initialization of particular kinds of objects is discussed where appropriate:

+   - Pointers: §7.2.2, §7.3.2, §7.4

+   - References: §7.7.1 (lvalues), §7.7.2 (rvalues)

# Section 6.3.5

# Initialization

+   - Arrays: §7.3.1, §7.3.2