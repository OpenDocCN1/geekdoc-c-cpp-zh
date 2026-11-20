In the above given sample program, we define a function called "factorial" that calculates the factorial of a given integer using recursion. The factorial of a number is the product of all positive integers up to that number. For example, the factorial of 4 is 4 * 3 * 2 * 1 = 24.

```
int result = factorial(4);
cout << result << endl; // prints 24
```

In the above given sample program, we call the "factorial" function with the parameter 4, and store the result in a variable called "result". We print the value of "result" to the console.

# Passing Arrays to Functions

In C++, we can pass arrays to functions as parameters. This allows us to perform operations on arrays using functions.

Example:

```
void printArray(int arr[], int size) {
for (int i = 0; i < size; i++) {
cout << arr[i] << " ";
}
cout << endl;
}
```

In the above given sample program, we define a function called "printArray" that takes an array of integers and its size as parameters. The function then iterates over the array and prints each element to the console.

```
int arr[] = {1, 2, 3, 4, 5};
printArray(arr, 5);
```

In the above given sample program, we define an array of integers called "arr" with size 5. We then call the "printArray" function with the array and