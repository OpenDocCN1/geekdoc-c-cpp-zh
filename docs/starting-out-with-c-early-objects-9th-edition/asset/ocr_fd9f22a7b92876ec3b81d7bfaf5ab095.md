# Program 15-6 (continued)

```
53 {
54 shapes[k]->setPosition(posX, posY);
55 posX += 10;
56 posY += 10;
57 };
58
59 // Draw all the shapes at their positions
60 for (int j = 0; j < shapes.size(); j++)
61 {
62 shapes[j]->draw();
63 }
64 return 0;
65 }
```

# Program Output

```
Drawing hexagon at 5 15
Drawing rectangle at 15 25
Drawing hexagon at 25 35
```

Program 15-6 affords another demonstration of dynamic binding and polymorphism. Consider in particular the statement
shapes[j]->draw();

which is executed a number of different times in the loop
for (int j = 0; j < shapes.size(); j++)
{
shapes[j]->draw();
}

The first time the statement is executed, it invokes the draw function on a hexagon object, while the second time, it invokes the draw function on a rectangle object. Because the two draw functions are in different classes, they produce different behavior.

Remember the following points about abstract base classes and pure virtual functions:

+   - When a class contains a pure virtual function, it is an abstract base class.
+   - Abstract base classes cannot be instantiated.
+   - Pure virtual functions are declared with the = 0 notation and have no body or definition.
+   - Pure virtual functions must be overridden in derived classes that need to be instantiated.

# Checkpoint

+   15.1 Explain the difference between static binding and dynamic binding.
+   15.2 Are virtual functions statically bound or dynamically bound?