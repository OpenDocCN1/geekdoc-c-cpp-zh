
## Section 7.3 Declaring and Creating Arrays

- To create an array object, specify the array's element type and the number of elements as part of an array-creation expression (p. 243) that uses keyword new.
- When an array is created, each element receives a default value—zero for numeric primitive-type elements, false for boolean elements and null for references.
- In an array declaration, the type and the square brackets can be combined at the beginning of the declaration to indicate that all the identifiers in the declaration are array variables.
- Every element of a primitive-type array contains a value of the array's declared type. Every element of a reference-type array is a reference to an object of the array's declared type.

## Section 7.4 Examples Using Arrays

- A program can create an array and initialize its elements with an array initializer (p. 245).
- Constant variables (p. 247) are declared with keyword final, must be initialized before they're used and cannot be modified thereafter.
- When a Java program executes, the JVM checks array indices to ensure that they're greater than or equal to 0 and less than the array's length. If a program uses an invalid index, Java generates an exception (p. 253) to indicate that an error occurred in the program at execution time.
- When a program is executed, array element indices are checked for validity—all indices must be greater than or equal to 0 and less than the length of the array. If an attempt is made to use an invalid index to access an element, an ArrayIndexOutOfBoundsException (p. 253) exception occurs.
- An exception indicates a problem that occurs while a program executes. The name "exception" suggests that the problem occurs infrequently—if the "rule" is that a statement normally executes correctly, then the problem represents the "exception to the rule."
- Exception handling (p. 255) enables you to create fault-tolerant programs.
- To handle an exception, place any code that might throw an exception (p. 253) in a try statement.
- The try block (p. 253) contains the code that might throw an exception, and the catch block (p. 253) contains the code that handles the exception if one occurs.
- You can have many catch blocks to handle different types of exceptions that might be thrown in the corresponding try block.
- When a try block terminates, any variables declared in the try block go out of scope.
- A catch block declares a type and an exception parameter. Inside the catch block, you can use the parameter's identifier to interact with a caught exception object.
- An exception object's toString method returns the exception's error message.

## Section 7.5 Case Study: Card Shuffling and Dealing Simulation

- The toString method of an object is called implicitly when the object is used where a String is expected (e.g., when printf outputs the object as a String using the %s format specifier or when the object is concatenated to a String using the + operator).

## Section 7.6 Enhanced for Statement

- The enhanced for statement (p. 258) allows you to iterate through the elements of an array or a collection without using a counter. The syntax of an enhanced for statement is:

```
for ( parameter : arrayName ) statement
```

where parameter has a type and an identifier (e.g., int number), and arrayName is the array through which to iterate.

- The enhanced for statement cannot be used to modify elements in an array. If a program needs to modify elements, use the traditional counter-controlled for statement.

## Section 7.7 Passing Arrays to Methods

- When an argument is passed by value, a copy of the argument's value is made and passed to the called method. The called method works exclusively with the copy.

- When an argument is passed by reference (p. 262), the called method can access the argument's value in the caller directly and possibly modify it.

- All arguments in Java are passed by value. A method call can pass two types of values to a method—copies of primitive values and copies of references to objects. Although an object's reference is passed by value (p. 262), a method can still interact with the referenced object by calling its public methods using the copy of the object's reference.

- To pass an object reference to a method, simply specify in the method call the name of the variable that refers to the object.

- When you pass an array or an individual array element of a reference type to a method, the called method receives a copy of the array or element's reference. When you pass an individual element of a primitive type, the called method receives a copy of the element's value.

- To pass an individual array element to a method, use the indexed name of the array.

## Section 7.9 Multidimensional Arrays

- Multidimensional arrays with two dimensions are often used to represent tables of values consisting of information arranged in rows and columns.

- A two-dimensional array (p. 268) with m rows and n columns is called an m-by-n array. Such an array can be initialized with an array initializer of the form

```
arrayType[][] arrayName = {{ row1 initializer }, { row2 initializer }, ... };
```

- Multidimensional arrays are maintained as arrays of separate one-dimensional arrays. As a result, the lengths of the rows in a two-dimensional array are not required to be the same.

- A multidimensional array with the same number of columns in every row can be created with an array-creation expression of the form

```
arrayType[][] arrayName = new arrayType[numRows][numColumns];
```

## Section 7.11 Variable-Length Argument Lists

- An argument type followed by an ellipsis (...) in a method's parameter list indicates that the method receives a variable number of arguments of that particular type. The ellipsis can occur only once in a method's parameter list. It must be at the end of the parameter list.

- A variable-length argument list (p. 278) is treated as an array within the method body. The number of arguments in the array can be obtained using the array's length field.

## Section 7.12 Using Command-Line Arguments

- Passing arguments to main (p. 279) from the command line is achieved by including a parameter of type String[] in the parameter list of main. By convention, main's parameter is named args.

- Java passes command-line arguments that appear after the class name in the Java command to the application's main method as Strings in the array args.

## Section 7.13 Class Arrays

- Class Arrays (p. 281) provides static methods that perform common array manipulations, including sort to sort an array, binarySearch to search a sorted array, equals to compare arrays and fill to place items in an array.

- Class System's arraycopy method (p. 281) enables you to copy the elements of one array into another.

## Section 7.14 Introduction to Collections and Class ArrayList

- The Java API's collection classes provide efficient methods that organize, store and retrieve data without requiring knowledge of how the data is being stored.
- An ArrayList<T> (p. 284) is similar to an array, but can be dynamically resized.
- The add method (p. 286) with one argument appends an element to the end of an ArrayList.
- The add method with two arguments inserts a new element at a specified position in an ArrayList.
- The size method (p. 286) returns the number of elements currently in an ArrayList.
- The remove method with a reference to an object as an argument removes the first element that matches the argument's value.
- The remove method with an integer argument removes the element at the specified index, and all elements above that index are shifted down by one.
- The contains method returns true if the element is found in the ArrayList, and false otherwise.

## Self-Review Exercises

### 7.1 Fill in the blank(s) in each of the following statements:

- a) Lists and tables of values can be stored in______.
- b) An array is a group of ______ (called elements or components) containing values that all have the same ______.
- c) The ______ allows you to iterate through the elements in an array without using a counter.
- d) The number used to refer to a particular array element is called the element's ______.
- e) An array that uses two indices is referred to as a(n) ______ array.
- f) Use the enhanced for statement to ______ to walk through double array numbers.
- g) Command-line arguments are stored in ______.
- h) Use the expression ______ to receive the total number of arguments in a command line. Assume that command-line arguments are stored in String[] args.
- i) Given the command java MyClass test, the first command-line argument is ______.
- j) A(n) ______ in the parameter list of a method indicates that the method can receive a variable number of arguments.

### 7.2 Determine whether each of the following is true or false. If false, explain why.

- a) An array can store many different types of values.
- b) An array index should normally be of type Float.
- c) An individual array element that's passed to a method and modified in that method will contain the modified value when the called method completes execution.
- d) Command-line arguments are separated by commas.

### 7.3 Perform the following tasks for an array called fractions:

- a) Declare a constant ARRAY_SIZE that's initialized to 10.
- b) Declare an array with ARRAY_SIZE elements of type double, and initialize the elements to 0.
- c) Refer to array element 4.
- d) Assign the value 1.667 to array element 9.
- e) Assign the value 3.333 to array element 6.
- f) Sum all the elements of the array, using a for statement. Declare the integer variable x as a control variable for the loop.

### 7.4 Perform the following tasks for an array called table:
