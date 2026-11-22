```
c = subtract_complex(a, abs_complex(b));
printf("\n\nSecond result = ");
print_complex(c);
printf("\n");
```

# Programming

+   1. Write functions `multiply_complex` and `divide_complex` to implement the operations of multiplication and division of complex numbers defined as follows:

```
$$(a + bi) \times (c + di) = (ac - bd) + (ad + bc)i$$
$$
\frac{(a + bi)}{(c + di)} = \frac{ac + bd}{c^2 + d^2} + \frac{bc - ad}{c^2 + d^2}i$$
```

# 10.5 Parallel Arrays and Arrays of Structures

Often a data collection contains items of different types or items that, although of the same type, represent quite distinct concepts. For example, the data used to represent a list of students might consist of an integer identification number and a type double gpa for each student. The data representing a polygon might be a list of the (x, y) coordinates of the polygon’s corners.

# Parallel Arrays

In Section 7.7, we learned how to represent such data collections using *parallel arrays* like these:

```
int id[50]; /* id numbers and */     /*
double gpa[50]; /* gpa's of up to 50 students */ */
double x[NUM_PTS], /* (x,y) coordinates of */
y[NUM_PTS]; /* up to NUM_PTS points */
```

Arrays id and gpa are called parallel arrays because the data items with the same subscript (for example, i) pertain to the same student (the ith student). Similarly, the ith elements of arrays x and y are the coordinates of one point. A better way to organize data collections like these is shown next.

# Declaring an Array of Structures

A more natural and convenient organization of student data or polygon points is to group the information pertaining to one student or to one point in a