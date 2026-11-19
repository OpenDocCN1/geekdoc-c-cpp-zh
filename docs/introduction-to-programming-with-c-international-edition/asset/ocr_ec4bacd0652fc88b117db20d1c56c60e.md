```
int result[6];
for (int i = 0, j = size - 1; i < size; i++, j--)
{
    result[j] = list[i];
}
return result;
}
void printArray(const int* list, int size)
{
    for (int i = 0; i < size; i++)
        cout << list[i] << " ";
}
int main()
{
    int list[] = {1, 2, 3, 4, 5, 6};
    int * p = reverse(list, 6);
    printArray(p, 6);
    return 0;
}
```

![](bbox=[0.2, 0.44, 0.9, 0.48])

The sample output is incorrect. Why? The reason is that the array result is stored in the activation record in the call stack. The memory in the call stack does not persist; when the function returns, the activation record used by the function in the call stack are thrown away from the call stack. Attempting to access the array via the pointer will result in erroneous and unpredictable values. To fix this problem, you have to allocate persistent storage for the result array so that it can be accessed after the function returns. We discuss the fix next.

# dynamic memory allocation

C++ supports dynamic memory allocation, which enables us to allocate persistent storage dynamically. The memory is created using the new operator. For example,

```
int * p = new int(4);
```

Here, new int tells the computer to allocate memory space for an int variable initialized to 4 at runtime, and the address of the variable is assigned to the pointer p. So you can access the memory through the pointer.

You can create an array dynamically. For example,

```
cout << "Enter the size of the array: ";
int size;
cin >> size;
int * list = new int[size];
```

Here, new int[size] tells the computer to allocate memory space for an int array with the specified number of elements, and the address of the array is assigned to list. The array created using the new operator is also known as a dynamic array. Note that when you create a regular array, its size must be known at compile time. It cannot be a variable. It must be a constant. For example,

# dynamic array

```
int numbers[40]; // 40 is a constant value
```