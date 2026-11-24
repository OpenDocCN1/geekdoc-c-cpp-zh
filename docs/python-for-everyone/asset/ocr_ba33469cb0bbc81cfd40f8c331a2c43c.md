An Internet search yields the fact that the volume of a pyramid is computed as

```
volume = 1/3 x height x base area
```

Because the base is a square, we have

```
base area = base length x base length
```

Using these two equations, we can compute the volume from the arguments.

# Step 5 Implement the function body.

In our example, the function body is quite simple. Note the use of the return statement to return the result.

```
def pyramidVolume(height, baseLength) :
    baseArea = baseLength * baseLength
    return height * baseArea / 3
```

# Step 6 Test your function.

After implementing a function, you should test it in isolation. Such a test is called a unit test. Work out test cases by hand, and make sure that the function produces the correct results.

For example, for a pyramid with height 9 and base length 10, we expect the area to be 1/3 x 9 x 100 = 300. If the height is 0, we expect an area of 0.

```
def main() :
    print("Volume: " + pyramidVolume(9, 10)
    print("Expected: 300")
    print("Volume: " + pyramidVolume(0, 10)
    print("Expected: 0")
```

The output conforms that the function worked as expected:

```
Volume: 300
Expected: 300
Volume: 0
Expected: 0
```

The complete program for calculating a pyramid's volume is provided below.

# ch05/pyramids.py

```
##
## This program defines a function for calculating a pyramid's volume and
# provides a unit test for the function.
#
#
def main() :
    print("Volume: ", pyramidVolume(9, 10)
    print("Expected: 300")
    print("Volume: ", pyramidVolume(0, 10)
    print("Expected: 0")

# Computes the volume of a pyramid whose base is a square.
# param height a float indicating the height of the pyramid
# param baseLength a float indicating the length of one side of the pyramid's base
# return the volume of the pyramid as a float
def pyramidVolume(height, baseLength)
    baseArea = baseLength * baseLength
    return height * baseArea / 3

# Start the program.
main()
```