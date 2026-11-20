The sizeof operator can be applied to an element in an array or to the whole array. When you apply the operator to an array name by itself, it produces the number of bytes occupied by the whole array, whereas when you apply it to a single element, it results in the number of bytes occupied by that element. In the last example, you could output the number of elements in ptr with the expression:

```
cout << (sizeof ptr)/sizeof ptr[0]);
```

The expression (sizeof ptr)/(sizeof ptr[0]) divides the number of bytes occupied by the whole array, by the number of bytes occupied by the first element. Because each array element occupies the same amount of memory, the result is the number of elements in the array. The code fragment you saw earlier that computed the average for an array of temperatures could be written like this:

```
double temperatures[] = {65.5, 68.0, 75.0, 75.5, 76.4, 73.8, 80.1};
double sum {};
for (auto t : temperatures)
    sum += t;
double average = sum/(sizeof temperatures)/sizeof temperatures[0]));
```

Of course, as I noted earlier, you can use _count() ( to obtain the number of array elements and this is much clearer and will result in a compile-time error message if you pass a pointer to it instead of an array name.

You can apply the sizeof operator to a type name, in which case the result is the number of bytes occupied by a variable of that type. In this case, the type name should be enclosed in parentheses. For example:

```
size_t long_size {sizeof(long)};
```

The variable long_size will be initialized with the value 4. The variable long_size is of type size_t to match the type of value produced by the sizeof operator. Using a different integer type for long_size may result in a warning message from the compiler.

# Constant Pointers and Pointers to Constants

You defined ptr in Ex4_08.cpp like this:

```
const char* ptr[] {
    "Robert Redford",          // Initializing a pointer array
    "Hopalong Cassidy",
    "Lassie",
    "Slim Pickens",
    "Boris Karloff",
    "Oliver Hardy"
};
```

Each pointer in the array is initialized with the address of a string literal, "Robert Redford", "Hopalong Cassidy", and so on. The type of a string literal is "array of const char", so you are storing the address of a const array in a const pointer. This prevents modification of the literal used as the initializer, which is quite a good idea. There is no ambiguity about the const-ness of the strings pointed to by the elements of the ptr array. If you now attempt to change these strings, the compiler flags this as an error at compile time.

However, you could still legally write this:

```
ptr[0] = ptr[1];
```