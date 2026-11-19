# Table 3.2 (Continued)

| 27 | perim = 2*m_length+2*m_width; |
| 28 | printf("Rectangle Perimeter = %8.2f\n",perim); } |
| 29 | void main (void) |
| 30 | { |
| 31 | CRectangles Rectangl; |
| 32 | CRectangles Rectangle2; |
| 33 | double length = 300; |
| 34 | double width = 150; |
| 35 | Rectangle1.DefineRectangle (length, width); |
| 36 | Rectangle2.DefineRectangle (length/2, width/2); |
| 37 | Rectangle1.ShowSpecs(); |
| 38 | Rectangle1.ShowArea(); |
| 39 | Rectangle1.ShowPerim(); |
| 40 | _getch(); |
| 41 | Rectangle2.ShowSpecs(); |
| 42 | Rectangle2.ShowArea(); |
| 43 | Rectangle2.ShowPerim(); |
| 44 | _getch(); |
| 45 | } |

brackets that normally enclose the function statements (clearly it’s “empty”). The empty constructor function is convenient because its use permits objects to be declared in a simple line of code and without arguments in the same way that ordinary variables are declared. It is possible to use multiple constructor functions in an “overloaded” form. With this approach, the same function name may be used with different argument lists. When a function call is made, the appropriate function form is chosen based on the argument list used in the function call. For clarity, we will not be using overloaded functions in our example programs.

Table 3.2 shows the use of the function DefineRectangle to serve as an unofficial constructor function and to define our rectangle objects as they are needed in the rest of the program. The DefineRectangle function is declared on line 09 and prototyped in lines 15–17 where it simply sets the member variables m_length and m_width to the values of the input arguments, just like the original constructor function in the previous example.

The operation of the program RectanglesEC can be seen in main() on lines 29–45 of Table 3.2. The declarations of Rectangl and Rectangle2