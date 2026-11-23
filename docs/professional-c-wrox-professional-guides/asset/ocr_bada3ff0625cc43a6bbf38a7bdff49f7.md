loop example, but to some programmers, it is easier to read because the starting value, ending condition, and per-iteration statement are all visible on one line.

```
for (int i = 0; i < 5; i++) {
    std::cout << "This is silly." << std::endl;
}
```

# The Range-Based for Loop

The range-based for loop is a fourth way of looping which has been added to the C++11 standard. It allows for easy iteration over elements of a list. This type of loop will work for C-style arrays, initializer lists (discussed in Chapter 9) and any type that has a begin() and end() function returning iterators. Since all containers in the STL have these begin() and end() functions, they will all work with this new range-based for loop. STL containers and iterators are explained in more details in Chapter 12.

The following example first defines a list of four integers. The range-based for loop will then iterate over every element in this list and increment its value by 2.

```
int arr[] = { 1, 2, 3, 4 };
for(auto& i : arr) {
    i += 2;
}
```

# Arrays

Arrays hold a series of values, all of the same type, each of which can be accessed by its position in the array. In C++, you must provide the size of the array when the array is declared. You cannot give a variable as the size — it must be a constant expression. C++11 relaxes this requirement a little by allowing the size of the array to be a constant expression or constexpr, which is discussed in Chapter 9. The code that follows shows the declaration of an array of 10 integers followed by a for loop that initializes each integer to zero.

```
int myArray[10];
for (int i = 0; i < 10; i++) {
    myArray[i] = 0;
}
```

The preceding example uses a for loop to initialize every element to zero. This can also be accomplished with the following one-liner.

```
int myArray[10] = {0};
```

Note that this is only possible if you want to initialize all values to zero. For example:

```
int myArray[10] = {2};
```