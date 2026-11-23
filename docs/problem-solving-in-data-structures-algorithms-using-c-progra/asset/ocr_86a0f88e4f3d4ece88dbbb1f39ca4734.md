+   - Value is assigned to the array
+   - Finally the value stored in array is printed to screen and the address used to store values is printed by using print2DArray() and print2DarrayAddress() function.

We can define a pointer array similar to an array of integer. The array element will store a pointer inside it.

# Program 1.8

```
1. void printArray(int* arr[], int count)
2. {
3.   int *ptr;
4.   for (int i = 0; i < count; i++)
5.   {
6.     ptr = arr[i];
7.     printf("% %d ", *ptr);
8.   }
9. }
```

```
1. void printArrayAddress(int* arr[], int count)
2. {
3.   int *ptr;
4.   for (int i = 0; i < count; i++)
5.   {
6.     ptr = arr[i];
7.     printf("Value is: %d, Address is: %p\n", *ptr, ptr);
8.   }
9. }
```

```
1. int main()
2. {
3.   int one = 1, two = 2, three = 3;
4.   int* arr[3];
5.   arr[0] = &one;
6.   arr[1] = &two;
7.   arr[2] = &three;
```