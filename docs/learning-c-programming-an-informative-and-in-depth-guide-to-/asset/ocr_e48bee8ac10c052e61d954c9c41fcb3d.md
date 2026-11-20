```
int main()
{
    struct person* personPtr, person1;
    personPtr = &person1;
    printf("Enter age: ");
    scanf_s("%d", &personPtr->age);
    printf("Enter weight: ");
    scanf_s("%f", &personPtr->weight);
    printf("Displaying:\n");
    printf("Age: %d\n", personPtr->age);
    printf("weight: %f", personPtr->weight);
    return 0;
}
```

Output:

![](bbox=[0.26, 0.53, 0.74, 0.6])

# 5.4: Advantages of Pointer

+   - A pointer simplifies code and increases efficiency; it is used to retrieve strings, trees, and other data types and is compatible with structures, arrays, and functions.
+   - Using the pointer, you may return several values from a function.
+   - It enables you to retrieve any memory address on the computer.