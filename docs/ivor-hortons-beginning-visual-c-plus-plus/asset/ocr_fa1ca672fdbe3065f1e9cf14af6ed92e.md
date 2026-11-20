The array variable, data, that you create here can store a reference to any one-dimensional array of elements of type int.

You can create a CLR array using the `gcnew` operator at the same time that you declare the array variable:

```
array<int>^ data = gcnew array<int>(100); // Create an array to store 100 integers
```

This statement creates a one-dimensional array with the name `data`. Note that an array variable is a tracking handle, so you must not forget the hat following the element type specification between the angled brackets. The number of elements appears between parentheses following the array type specification, so this array contains 100 elements, each of which can store a value of type `int`. Of course, you can also use functional notation to initialize the variable `data`:

```
array<int>^ data(gcnew array<int>(100)); // Create an array to store 100 integers
```

Just like native C++ arrays, CLR array elements are indexed from zero, so you could set values for the elements in the `data` array like this:

```
for(int i = 0; i < 100; i++)
    data[i] = 2*(i+1);
```

This loop sets the values of the elements to 2, 4, 6, and so on up to 200. Elements in a CLR array are objects; here you are storing objects of type `Int32` in the array. Of course, these behave like ordinary integers in arithmetic expressions, so the fact that they are objects is transparent in such situations.

The number of elements appears in the loop control expression as a literal value. It would be better to use the `Length` property of the array that records the number of elements, like this:

```
for(int i = 0 ; i < data->Length ; i++)
    data[i] = 2*(i+1);
```

To access the `Length` property, you use the `->` operator, because `data` is a tracking handle and works like a pointer. The `Length` property records the number of elements in the array as a 32-bit integer value. If you need it, you can get the array length as a 64-bit value through the `LongLength` property.

You can also use the `for each` loop to iterate over all the elements in an array:

```
array<int>^ values = { 3, 5, 6, 8, 6};
for each(int item in values)
{
    item = 2*item + 1;
    Console::Write("{0,5}",item);
}
```

The first statement demonstrates that you can initialize an array handle with an array defined by a set of values. The size of the array is determined by the number of initial values between the braces, in this case five, and the values are assigned to the elements in sequence. Thus the handle `values`