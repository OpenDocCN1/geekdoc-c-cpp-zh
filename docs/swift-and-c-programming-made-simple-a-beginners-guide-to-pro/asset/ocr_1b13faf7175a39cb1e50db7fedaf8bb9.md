```
int main() {
    Rectangle rect;
    rect.length = 5.0;
    rect.width = 3.0;

    Circle circle;
    circle.radius = 4.0;

    printArea(&rect);
    printArea(&circle);

    return 0;
}
...
```

In this example, we have a base class `Shape` with a pure virtual method `calculateArea()`. The `Rectangle` and `Circle` classes are derived from the `Shape` class and provide their own implementations of the `calculateArea()` method. The `printArea()` function takes a pointer to a `Shape` object and calls its `calculateArea()` method, demonstrating polymorphic behavior.

# ## Conclusion

In this chapter, we explored object-oriented programming (OOP) concepts in C++. We learned about classes and