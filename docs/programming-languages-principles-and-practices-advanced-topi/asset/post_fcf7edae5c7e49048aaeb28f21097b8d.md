
An alternative view of the subtype relation is to _define_ it in terms of sharing operations. That is, a type _S_ is a subtype of a type _T_ if and only if all of the operations on values of type _T_ can also be applied to values of type _S_. With this definition, a subset may not be a subtype, and a subtype may not be a subset. This view, however, is a little more abstract than the approach we take in this chapter.

Inheritance in object-oriented languages can also be viewed as a subtype mechanism, in the same sense of sharing operations as just described, with a great deal more control over which operations are inherited.

## 8.3.4 Arrays and Functions

The set of all functions _f_: _U_ → _V_ can give rise to a new type in two ways: as an **array type** or as a **function type**. When _U_ is an ordinal type, the function _f_ can be thought of as an **array** with **index type** _U_ and **component type** _V_: if _i_ is in _U_, then _f_(_i_) is the _i_th component of the array, and the whole function can be represented by the sequence or tuple of its values (_f_(0)..., _f_(_high_)), where _low_ is the smallest element in _U_ and _high_ is the largest. (For this reason, array types are sometimes referred to as **sequence types**.) In C, C++, and Java the index set is always a positive integer range beginning at zero, while in Ada any ordinal type can be used as an index set.

Typically, array types can be defined either with or without sizes, but to define a _variable_ of an array type it's typically necessary to specify its size at translation time, since arrays are normally allocated statically or on the stack (and thus a translator needs to know the size). For example, in C we can define array types as follows:

```
typedef int TenIntArray [10];
typedef int IntArray [];
```

and we can now define variables as follows:

```
TenIntArray x;
int y[5];
int z[] = {1,2,3,4};
IntArray w = {1,2};
```

Note that each of these variables has its size determined statically, either by the array type itself or by the initial value list: x has size 10, y, 5; z, 4; and w, 2. Also, it is illegal to define a variable of type IntArray without giving an initial value list:

```
IntArray w; /* illegal C! */
```

Indeed, in C the size of an array cannot even be a computed constant—it must be a literal:

```
const int CSize = 5;
int x[CSize]; /* illegal C, ok in C++ (see Section 8.6.2) */
int x[Size*Size] /* illegal C, ok in C++ */
```

And, of course, any attempt to dynamically define an array size is illegal (in both C and C++):

```
int f(int size) {
 int a[size]; /* illegal */
 ...
}
```

C does allow arrays without specified size to be parameters to functions (these parameters are essentially pointers—see later in this section):

```
int array_max(int a[], int size){
 int temp; int i;
 assert(size > 0);
 temp = a[0];
 for (i = 1; i < size; i++)
 if (a[i] > temp) temp = a[i];
 return temp;
}
```

Note in this code that the size of the array had to be passed as an additional parameter. The size of an array is not part of the array (or of an array type) in C (or C++).

Java takes a rather different approach to arrays. Like C, Java array indexes must be nonnegative integers starting at 0. However, unlike C, Java arrays are always dynamically (heap) allocated. Also, unlike C, in Java the size of an array can be specified completely dynamically, but once specified cannot change unless reallocated. While the size is not part of the array type, the size _is_ part of the information stored when an array is allocated (and is called its **length**). Arrays can also be defined using C-like syntax, or in an alternate form that associates the “array” property more directly with the component type. Figure 8.3 contains an example of some array declarations and array code in Java packaged into a runnable example.

```
import java.io.*;
import java.util.Scanner;

public class ArrayTest{

 static private int array_max(int[] a) { // note location of []
 int temp;
 temp = a[0];
 // length is part of a
 for (int i = 1; i < a.length; i++)
 if (a[i] > temp) temp = a[i];
 return temp;
 }

 public static void main (String args[]){ // this placement of [] also
 // allowed
 System.out.print("Input a positive integer: ");
 Scanner reader = new Scanner(System.in);
 int size = reader.nextInt();
 int[] a = new int[size]; // Dynamic array allocation
 for (int i = 0; i < a.length; i++) a[i] = i;
 System.out.println(array_max(a));
 }
}
```

### Figure 8.3 A Java program demonstrating the use of arrays

Ada, like C, allows array types to be declared without a size (so-called unconstrained arrays) but requires that a size be given when array variables (but not parameters) are declared. For example, the declaration

```
type IntToInt is array (integer range <>) of integer;
```

creates an array type from a subrange of integers to integers. The brackets "<>" indicate that the precise subrange is left unspecified. When a variable is declared, however, a range must be given:

```
table : IntToInt(-10..10);
```

Unlike C (but like Java), array ranges in Ada can be given dynamically. Unlike Java, Ada does not allocate arrays on the heap, however (see Chapter 10). Figure 8.4 represents a translation of the Java program of Figure 8.3, showing how arrays are used in Ada.

```
with Text_IO; use Text_IO;
with Ada.Integer_Text_IO;
use Ada.Integer_Text_IO;
procedure ArrTest is
type IntToInt is array (INTEGER range <>) of INTEGER;
function array_max(a: IntToInt) return integer is
temp: integer;
begin
temp := a(a'first); -- first subscript value for a
-- a'range = set of legal subscripts
for i in a'range loop
if a(i) > temp then
temp := a(i);
end if;
end loop;
return temp;
end array_max;

size: integer;

begin
put_Line("Input a positive integer: ");
get(size);
declare
x: IntToInt(1..size); -- dynamically sized array
max: integer;
begin
For i in x'range Loop -- x'range = 1..size
x(i) := i;
end Loop;
put(array_max(x));
new_Line;
end;
end ArrTest;
```

### Figure 8.4 An Ada program demonstrating the use of arrays, equivalent to the Java program of Figure 8.3

Multidimensional arrays are also possible, with C/C++ and Java allowing arrays of arrays to be declared:

```
int x[10][20]; /* C code */
int[][] x = new int [10][20]; // Java code
```

Ada and Fortran have separate multidimensional array constructs as in the following Ada declaration:

```
type Matrix_Type is
array (1..10,-10..10) of integer;
```

In Ada this type is viewed as different from the type:

```
type Matrix_Type is
array (1..10) of array (-10..10) of integer;
```

Variables of the first type must be subscripted as x(i,j), while variables of the second type must be subscripted as in x(i)(j). (Note that square brackets are never used in Ada.)

Arrays are perhaps the most widely used type constructor, since their implementation can be made extremely efficient. Space is allocated sequentially in memory, and indexing is performed by an offset calculation from the starting address of the array. In the case of multidimensional arrays, allocation is still linear, and a decision must be made about which index to use first in the allocation scheme. If x is defined (in Ada) as follows:

x: array (1..10,-10..10) of integer;
then x can be stored as x[1-10], x[1-9], x[1-8],..., x[1,10], x[2-10], x[2-9],
and so on (row-major form) or as x[1-10], x[2-10], x[3-10],..., x[10-10],
x[1-9], x[2-9], and so on (column-major form). Note that if the indices can be supplied separately (from left to right), as in the C declaration.

```
int x[10][20];
```

then row-major form must be used. Only if all indices must be specified together can column-major form be used (in FORTRAN this is the case, and column-major form is generally used).

Multidimensional arrays have a further quirk in C/C++ because of the fact that the size of the array is not part of the array and is not passed to functions (see the previous array_max function in C). If a parameter is a multidimensional array, then the size of all the dimensions except the first must be specified in the parameter declaration:

```
int array_max (int a[][20] , int size)
/* size of second dimension required ! */
```

The reason is that, using row-major form, the compiler must be able to compute the distance in memory between a[i] and a[i+1], and this is only possible if the size of subsequent dimensions is known at compile time. This is not an issue in Java or Ada, since the size of an array is carried with an array value dynamically.

Functional languages usually do not supply an array type, since arrays are specifically designed for imperative rather than functional programming. Some functional languages have imperative constructs, though, and those that do often supply some sort of array mechanism. Scheme has, for example, a **vector** type, and some versions of ML have an array module. Typically, functional languages use the **list** in place of the array, as discussed in Chapter 3.

General function and procedure types can also be created in some languages. For example, in C we can define a function type from integers to integers as follows:

```
typedef int (*IntFunction)(int);
```

and we can use this type to define either variables or parameters:

```
int square(int x) { return x*x; }
IntFunction f = square;
int evaluate(IntFunction g, int value)
{ return g(value); }
...
printf("%d\n", evaluate(f,3)); /* prints 9 */
```
