In such a way, the data to process together are nearer each other in memory, and this allows to optimize the data cache usage, and to reference such data using more compact instructions, so optimizing also code cache usage.

# Grouping function arguments

If a function receives at least six arguments, and it is called in a loop using the same values except at most two of them, then before the loop define a structure containing all the arguments, and pass this structure to the function.

For example, instead of the following code:

```
```cpp
for (int i = 0; i < 1000; ++i) {
  f(i, a1, a2, a3, a4, a5, a6, a7, a8);
}
```
```

write the following:

```
```cpp
struct {
  int i;
  type a1, a2, a3, a4, a5, a6, a7, a8;
} s;
s.a1 = a1; s.a2 = a2; s.a3 = a3; s.a4 = a4;
s.a5 = a5; s.a6 = a6; s.a7 = a7; s.a8 = a8;
for (int i = 0; i < 1000; ++i) {
  s.i = i;
  f(s);
}
```
```

If a function receives few arguments, they are placed directly into processor registers, and therefore their passing is very fast; but if the arguments are not so few, they must be allocated in the stack at every call, even if they have not been changed.

If instead only the address of a structure is passed to the function, this address is probably placed in a register, and, after the initialization of the structure, only the fields of the structure that are changed between successive calls must be assigned.

# Use of containers member functions