
If you use this deprecated function, you'll get a compilation error or warning. For example, GCC gives the following warning:

```
warning: 'void func()' is deprecated: Unsafe function, please use xyz
```

## [[likely]] and [[unlikely]]

The likelihood attributes [[likely]] and [[unlikely]] can be used to help the compiler in optimizing code. These attributes can, for example, be used to mark branches of if and switch statements according to how likely it is that a branch will be taken. However, these attributes are rarely required. Compilers and hardware these days have powerful branch prediction to figure it out themselves, but in certain cases, such as performance critical code, you might have to help the compiler. The syntax is as follows:

```
int value = /* ... */;
if (value > 11) [[unlikely]] { /* Do something ... */ }
else { /* Do something else ... */ }

switch (value)
{
    [[likely]] case 1:
    // Do something ...
    break;

    case 2:
    // Do something ...
    break;

    [[unlikely]] case 12:
    // Do something ...
    break;
}
```

## [[assume]]

The [[assume]] attribute allows the compiler to assume that certain expressions are true without evaluating them at run time. The compiler can use such assumptions to better optimize the code. As an example, let's look at the following function:

```
int divideBy32(int x)
{
    return x / 32;
}
```

The function accepts a signed integer, so the compiler has to produce code to make sure the division works for both positive and negative numbers. If you are sure that x will never be negative, and for some reason you cannot make x of type unsigned, you can add an assumption as follows:

```
int divideBy32(int x)
{
    [[assume (x >= 0)]];
    return x / 32;
}
```

With this assumption in place, the compiler can omit any code to handle negative numbers and optimize the division into a single instruction, a simple right shift of five bits.

### C-Style Arrays

> WARNING This section briefly explains C-style arrays, as you will encounter them in legacy code. However, in C++, it is best to avoid C-style arrays and instead use Standard Library functionality, such as std::array and vector, discussed in the following two sections.

Arrays hold a series of values, all of the same type, each of which can be accessed by its position in the array. In C++, you must provide the size of the array when the array is declared. You cannot give a variable as the size—it must be a constant, or a constant expression (constexpr). Constant expressions are discussed in Chapter 9. The code that follows shows the declaration of an array of three integers followed by three lines to initialize the elements to 0:

```cpp
int myArray[3];
myArray[0] = 0;
myArray[1] = 0;
myArray[2] = 0;
```

> WARNING In C++, the first element of an array is always at position 0, not position 1! The last position of the array is always the size of the array minus 1!

The "Loops" section later in this chapter discusses how you could use loops to initialize each element of an array. However, instead of using loops or the previous initialization mechanism, you can also accomplish zero initialization with the following one-liner:

```cpp
int myArray[3] = { 0 };
```

You can even drop the 0.

```cpp
int myArray[3] = {};
```

Finally, the equal sign is optional as well, so you can write this:

```cpp
int myArray[3] {};
```

An array can be initialized with an initializer list, in which case the compiler deduces the size of the array automatically. Here's an example:

```cpp
int myArray[] { 1, 2, 3, 4 }; // The compiler creates an array of 4 elements.
```

If you do specify the size of the array and the initializer list has fewer elements than the given size, the remaining elements are set to 0. For example, the following code sets only the first element in the array to the value 2 and sets all others to 0:

```cpp
int myArray[3] { 2 };
```

To get the size of a stack-based C-style array, you can use the `std::size()` function, defined in `<array>`. It returns an `std::size_t`, which is an unsigned integer type defined in `<cstddef>`. Here is an example:

```
std::size_t arraySize { std::size(myArray) };
```

> NOTE In legacy code, you might see `size_t` being used without the `std` namespace qualification, without using `namespace std` directive, and without a using declaration: `std::size_t`. This does not work any longer when you use `import std`, as that imports everything into the `std` namespace. Hence, you need either to use `std::size_t` or to use a proper using directive or declaration. Alternatively, Chapter 11 explains that you can import the named module `std.compat` instead of `std`, but this is not recommended for new code.

> NOTE C++23 introduces a literal suffix `uz` for type `std::size_t`, for example, `42uz`.

An older trick to get the size of a stack-based C-style array was to use the `sizeof` operator. The `sizeof` operator returns the size of its argument in bytes. To get the number of elements in a stack-based array, you divide the size in bytes of the array by the size in bytes of the first element. Here’s an example:

```
std::size_t arraySize { sizeof(myArray) / sizeof(myArray[0]) };
```

The preceding examples show a one-dimensional array of integers, which you can think of as a line of integers, each with its own numbered compartment. C++ allows multidimensional arrays. You might think of a two-dimensional array as a checkerboard, where each location has a position along the x-axis and a position along the y-axis. Three-dimensional arrays can be pictured as a cube, while higher-dimensional arrays are harder to visualize. The following code shows the syntax for creating a two-dimensional array of characters for a tic-tac-toe board and then putting an “o” in the center square:

```
char ticTacToeBoard[3][3];
ticTacToeBoard[1][1] = 'o';
```

Figure 1.1 shows a visual representation of this board with the position of each square.

## std::array

The arrays discussed in the previous section come from C and still work in C++. However, C++ has a special type for fixed-size containers called `std::array`, defined in `<array>`. It’s basically a thin wrapper around C-style arrays.

| ticTacToeBoard[0][0] | ticTacToeBoard[0][1] | ticTacToeBoard[0][2] |
|---|---|---|
| ticTacToeBoard[1][0] | ticTacToeBoard[1][1] | ticTacToeBoard[1][2] |
| ticTacToeBoard[2][0] | ticTacToeBoard[2][1] | ticTacToeBoard[2][2] |

FIGURE 1.1

There are a number of advantages to using `std::array` instead of C-style arrays. They always know their own size, are not automatically cast to a pointer to avoid certain types of bugs, and have iterators to easily loop over the elements. Iterators are discussed in detail in Chapter 17, “Understanding Iterators and the Ranges Library.”

The following example demonstrates how to use the `array` container. The array type is a _class template_ accepting a number of _class template parameters_ that allow you to specify how many elements you want to store in the container and their type. You provide _class template arguments_ for class template parameters by specifying them between the angle brackets after `array`, as in `array<int, 3>`. Chapter 12, “Writing Generic Code with Templates,” discusses templates in detail. However, for now, just remember that you have to specify two arguments between the angle brackets; the first represents the type of the elements in the array, and the second represents the size of the array.

```cpp
array<int, 3> arr = { 9, 8, 7 };
println("Array size = {}", arr.size());
println("2nd element = {}", arr[1]);
```

C++ supports _class template argument deduction_ (CTAD), as discussed in detail in Chapter 12. For now, it’s enough to remember that this allows you to avoid having to specify the template arguments between angle brackets for certain class templates. CTAD works only when using an initializer because the compiler uses this initializer to automatically deduce the template arguments. This works for `std::array`, allowing you to define the previous array as follows:

```cpp
array arr { 9, 8, 7 };
```

> NOTE C-style arrays and `std::array` have a fixed size, which must be known at compile time. They cannot grow or shrink at run time.

If you want an array with a dynamic size, it is recommended to use `std::vector`, as explained in the next section. A `vector` automatically increases in size when you add new elements to it.

## std::vector

The C++ Standard Library provides a number of different non-fixed-size containers that can be used to store information. `std::vector`, declared in `<vector>`, is an example of such a container. The `vector` class replaces the concept of C-style arrays with a much more flexible and safer mechanism.
