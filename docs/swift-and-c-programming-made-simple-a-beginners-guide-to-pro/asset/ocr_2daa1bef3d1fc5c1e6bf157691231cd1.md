```
}
}
...
```

In this code snippet, we define a struct called `Point` with two properties: `x` and `y`. We also have a method called `printCoordinates` that prints the coordinates of the point.

We can create instances of the struct and access its properties and methods. Here's an example:

```
````swift
var point = Point(x: 10, y: 20)
print(point.x) // Output: 10
print(point.y) // Output: 20
point.printCoordinates() // Output: (10, 20)
````
```

In this code snippet, we create a `Point` instance and access its `x` and `y` properties. We also call the `printCoordinates` method on the `point` instance.

Structs can also have initializers, computed properties, and be extended with additional functionality. They are commonly used to represent simple data structures, such as geometric shapes, coordinates, or data models.