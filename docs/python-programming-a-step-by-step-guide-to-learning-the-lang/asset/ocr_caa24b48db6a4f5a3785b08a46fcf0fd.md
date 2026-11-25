```
# Create two rectangles
rect1 = Rectangle(4, 5)
rect2 = Rectangle(3, 6)
# Compare the rectangles using the '<' operator
if rect1 < rect2:
    print("Rectangle 1 has a smaller area than Rectangle 2")
else:
    print("Rectangle 1 has a larger area than Rectangle 2")
```

In this program, we define a class Rectangle with attributes width and height, and methods area and __lt__. The area method calculates the area of the rectangle by multiplying the width and height. The __lt__ method overloads the '<' operator and compares the areas of two rectangles.

We then create two instances of the Rectangle class and use the '<' operator to compare them. The output of the program will depend on the dimensions of the rectangles we create. If rect1 has a smaller area than rect2, the program will print "Rectangle 1 has a smaller area than Rectangle 2", otherwise it will print "Rectangle 1 has a larger area than Rectangle 2".

# 12.5 Summary

In Python, we can customize the behavior of operators for our own classes by overloading them with special methods. We can overload various operators such as the addition and subtraction operators, bitwise operators, and relational operators. To overload the addition operator '+', we use the special method "add", and for the subtraction operator '-', we use the "sub" method. For the bitwise operators '&', '|', '^', and '~', we can overload them with the "and", "or", "xor", and "invert" methods respectively. We can also overload the relational operators such as '<', '>', '<=', '>=', and '==' by defining the "__lt__", "__gt__", "__le__", "__ge__", and "__eq__" methods respectively. By overloading operators, we can define custom behavior for our classes that can simplify the code and make it more intuitive to use.

# Review Questions

+   1. What is operator overloading in Python?
+   2. How can we overload the addition operator '+' in Python?