```
```cpp
...cpp
int size;
std::cout << "Enter the size of the array: ";
std::cin >> size;
```
```

```
```cpp
int* numbers = new int[size]; // Dynamic allocation of an integer array
```
```

```
```cpp
// Accessing and manipulating elements of the dynamically allocated array
for (int i = 0; i < size; i++) {
    numbers[i] = i * 10;
}
```
```

```
```cpp
// Printing the elements of the dynamically allocated array
for (int i = 0; i < size; i++) {
    std::cout << "Element at index " << i << ": " << numbers[i] << std::endl;
}
```
```

```
```cpp
delete[] numbers; // Deallocating the dynamically allocated memory for the array
...
```
```

In this example, the user is prompted to enter the size of the array. The memory for the array is dynamically allocated using the `new` operator. The elements of the array are