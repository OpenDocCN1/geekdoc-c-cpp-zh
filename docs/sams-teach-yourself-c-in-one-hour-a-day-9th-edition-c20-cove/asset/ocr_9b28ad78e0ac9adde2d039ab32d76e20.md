```
19: cout << scientific << "Scientific Pi = " << Pi << endl;
20: cout << endl << "Enter a radius: ";
21: double radius = 0.0;
22: cin >> radius;
23: cout << "Area of circle: " << 2*Pi*radius*radius << endl;
24:
25: return 0;
26:
27: }
```

# Output

```
Pi = 3.14286

Setting precision to 7:
Pi = 3.142857
Fixed Pi = 3.1428571
Scientific Pi = 3.1428571e+000

Setting precision to 10:
Pi = 3.1428571429e+000
Fixed Pi = 3.1428571429
Scientific Pi = 3.1428571429e+000

Enter a radius: 9.99
Area of circle: 6.2731491429e+002
```

# Analysis

The output demonstrates how increasing the precision to 7 in Line 10 and to 10 in Line 16 changes the display of the value of pi. Also note how the manipulator `scientific` results in the calculated area of the circle being displayed as `6.2731491429e+002`.

# Aligning Text and Setting Field Width by Using std::cout

You can use manipulators such as `setw()` to set the width of a field, in characters. Then, any insertion made to the stream is right-aligned in the specified width. Similarly, you can use `setfill()` to determine what character fills the empty area in such a situation, as demonstrated in Listing 27.3.

# Input

**Listing 27.3 Setting the Width of a Field via `setw()` and the Fill Characters by Using `setfill()` Manipulators**

```
0: #include <iostream>
```