```
union ExampleUnion {
    int intValue;
    float floatValue;
    char stringValue[20];
};
```

In this example, the union **ExampleUnion** can hold an integer, a floating-point number, or a string, but only one of these at a time.

# *Use Cases of Unions:*

+   1. Memory Optimization:
+   Unions are beneficial when you want to save memory by using the same storage space for different types. For instance, consider a situation where you need to represent a value that can be either an integer or a floating-point number. Using a union, you can efficiently store the value without allocating separate memory for each type.

```
union Number {
    int intValue;
    float floatValue;
};

// Usage
union Number num;
num.intValue = 42;
printf("Value as integer: %d\n", num.intValue);

num.floatValue = 3.14;
printf("Value as float: %f\n", num.floatValue);
```

+   2. Tagged Unions:
+   You can use unions to create tagged unions, where an additional variable indicates the type of data stored. This approach is useful in scenarios where the type of data needs to be explicitly known.