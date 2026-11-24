In this example, ptr is declared as a pointer to an integer, and it is assigned the address of the num variable using the address-of operator &. Now, ptr points to the memory location where num is stored.

Initialization of pointers can be combined with declaration, as shown below:

```
int main() {
    int num = 42;
    int *ptr = &num; // declare and initialize the pointer

    // Now ptr points to the memory location of num
    return 0;
}
```

Dereferencing a pointer involves accessing the value stored at the memory address it points to. This is done using the dereference operator *. Let's explore this concept further:

```
int main() {
    int num = 42;
    int *ptr = &num; // pointer initialized with the address of
    num

    // Dereferencing the pointer to access the value
    printf("Value of num: %d\n", *ptr);

    // Modifying the value through the pointer
    *ptr = 100;
    printf("Modified value of num: %d\n", num);

    return 0;
}
```

Here, the *ptr expression dereferences the pointer, allowing us to access and modify the value stored at the memory location it points to. In this case, we print the original value of num and then modify it through the pointer.