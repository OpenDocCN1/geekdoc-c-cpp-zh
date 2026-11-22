# “Arithmetic” Project: Memory Layout and Registers

For our project, we have two memory addresses (locations) that we call “a” and “b”. We can think about “a” and “b” as names of their respective addresses (locations). Now we introduce a special notation where [a] means contents at the memory address (location) “a”. If we use C or C++ language to write our project we declare and define memory locations “a” and “b” as:

```
static int a, b;
```

By default, when we load a program, static memory locations are filled with zeroes, and we can depict our initial memory layout after loading the program as shown in Picture x64.1.3. Addresses are twice as long in x64 Windows and for readability they are shown as split in half by “~” character.

![](bbox=[0.112, 0.36, 0.885, 0.84])

Picture x64.1.3