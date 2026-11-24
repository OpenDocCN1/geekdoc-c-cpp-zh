You can declare a pointer to this function as follows:

```
int (*addPtr)(int, int);
addPtr = add; // Pointing to the 'add' function
```

**Using Pointers to Functions:** Once you've declared a pointer to a function, you can use it to call the function it points to. This is done by dereferencing the pointer and using the function call syntax:

```
int result = (*addPtr)(3, 5); // Calls the 'add' function through
the pointer
```

However, C allows a more concise syntax for function pointers, making the above equivalent to:

```
int result = addPtr(3, 5); // Same as (*addPtr)(3, 5)
```

This concise syntax is often preferred for its readability.

# **Practical Applications:**

**Callback Functions:** One of the primary use cases of function pointers is in implementing callback functions. A callback is a function passed as an argument to another function, which is then invoked inside the called function.

```
void performOperation(int a, int b, int (*operation)(int, int)) {
    int result = operation(a, b);
    printf("Result: %d\\n", result);
}
```

You can use this function with various operations:

```
int add(int a, int b) {
    return a + b;
```