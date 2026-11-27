```
```scala
class Compass {
    val directions = List("north", "east", "south", "west")
    var bearing = 0
    print("Initial bearing: ")
    println(direction)
}
```
```

The whole block of code following the class definition is actually the constructor. Our constructor has a list of directions and a bearing, which is simply an index for the directions. Later, turning will manipulate the bearing. Next, there are a couple of convenience methods to show the user of the class the current direction, in English:

```
```scala
def direction() = directions(bearing)

def inform(turnDirection: String) {
    println("Turning " + turnDirection + ". Now bearing " + direction)
}
```
```

The constructor continues with method definitions. The direction method just returns the element of directions at the index of bearing. Scala conveniently allows an alternate syntax for one-line methods, omitting the braces around the method body.

The inform method prints a friendly message whenever the user turns. It takes a simple parameter, the direction of the turn. This method doesn't return a value. Let's look at the methods to handle turns.

```
```scala
def turnRight() {
    bearing = (bearing + 1) % directions.size
    inform("right")
}

def turnLeft() {
    bearing = (bearing + (directions.size - 1)) % directions.size
    inform("left")
}
```
```

The turns method changes the bearing based on the direction of the turn. The % operator is modular division. (This operator does a division operation, discarding the quotient and returning only the remainder.) The result is that right turns add one to the bearing and left turns subtract one, wrapping the result accordingly.

# Auxiliary Constructors

You've seen how the basic constructor works. It's a code block that initializes classes and methods. You can have alternate constructors as well. Consider this Person class, with two constructors: