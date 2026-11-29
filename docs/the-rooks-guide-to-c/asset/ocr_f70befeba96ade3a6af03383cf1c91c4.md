![](bbox=[0.27, 0.135, 0.76, 0.38])

Figure 23.1: Pairing Strings and ints in a map object

Perhaps you want to create the object with some initial values:

```
```cpp
std::map<std::string,int> students =
  { {"John", 19},
    {"Max", 19},
    {"Christine", 20},
    {"Maria", 18} };
```
```

This code produces a structure like in Figure 23.1. With these names and ages paired, we can now retrieve the ages using the names.

```
```cpp
string name = "Christine";
std::cout << name << " is " << students[name]
          << " years old." << std::endl;

// This code prints:
// Christine is 20 years old.
```
```

New students may also be added in the following way:

```
```cpp
students["June"] = 18;
students["Omar"] = 19;
```
```