# # C-Style Arrays

> > WARNING This section briefly explains C-style arrays, as you will encounter them in legacy code. However, in C++, it is best to avoid C-style arrays and instead use Standard Library functionality, such as std::array and vector, discussed in the following two sections.

Arrays hold a series of values, all of the same type, each of which can be accessed by its position in the array. In C++, you must provide the size of the array when the array is declared. You cannot give a variable as the size—it must be a constant, or a constant expression (constexpr). Constant expressions are discussed in Chapter 9. The code that follows shows the declaration of an array of three integers followed by three lines to initialize the elements to 0:

```
```cpp
int myArray[3];
myArray[0] = 0;
myArray[1] = 0;
myArray[2] = 0;
```
```

> > WARNING In C++, the first element of an array is always at position 0, not position 1! The last position of the array is always the size of the array minus 1!

The "Loops" section later in this chapter discusses how you could use loops to initialize each element of an array. However, instead of using loops or the previous initialization mechanism, you can also accomplish zero initialization with the following one-liner:

```
```cpp
int myArray[3] = { 0 };
```
```

You can even drop the 0.

```
```cpp
int myArray[3] = {};
```
```

Finally, the equal sign is optional as well, so you can write this:

```
```cpp
int myArray[3] {};
```
```

An array can be initialized with an initializer list, in which case the compiler deduces the size of the array automatically. Here's an example:

```
```cpp
int myArray[] { 1, 2, 3, 4 }; // The compiler creates an array of 4 elements.
```
```

If you do specify the size of the array and the initializer list has fewer elements than the given size, the remaining elements are set to 0. For example, the following code sets only the first element in the array to the value 2 and sets all others to 0:

```
```cpp
int myArray[3] { 2 };
```
```