![](bbox=[0.02, 0.11, 0.88, 0.22])

FIGURE 7.1 Counting fence posts.

# # Initializing Arrays

You can initialize a simple array of built-in types, such as integers and characters, when you first declare the array. After the array name, put an equal sign and a list of comma-separated values enclosed in squiggly brace marks:

```
```cpp
int post[10] = { 0, 10, 20, 30, 40, 50, 60, 70, 80, 90 };
```
```

This declares post to be an array of 10 integers. It assigns post[0] the value 0, post[1] the value 1, and so forth up to post[9] equaling 90.

If you omit the size of the array, an array just big enough to hold the initialization is created. Consider this statement:

```
```cpp
int post[] = { 10, 20, 30, 40, 50 };
```
```

An integer array with five elements is created with post[0] equal to 10, post[1] equal to 20, and so on.

The built-in C++ function sizeof( ) can be used to count the number of elements in an array:

```
```cpp
const int size = sizeof(post) / sizeof(post[0]);
```
```

This example obtains the size of the post array by dividing the size of the entire array by the size of an individual element in the array. The result is the number of members in the array.

You cannot initialize more elements than you've declared for the array. This statement generates a compiler error:

```
```cpp
int post[5] = { 10, 20, 30, 40, 50, 60 };
```
```

The error occurs because a five-element array has been initialized with six values. It is permitted to initialize an array with fewer values than it holds, as in this statement:

```
```cpp
int long[5] = { 10, 20 };
```
```