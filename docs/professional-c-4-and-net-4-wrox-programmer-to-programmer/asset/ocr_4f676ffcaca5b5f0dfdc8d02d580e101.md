If you use brackets with C++/CLI, you create a native C++ array but not an array that is based on the Array class. To create .NET arrays, C++/CLI introduced the array keyword. This keyword uses a generic-like syntax with angle brackets. Within the angle brackets, the type of the elements is defined. C++/CLI supports array initializers with the same syntax as C#:

```
// C++/CLI
array<int>^ arr1 = gcnw array<int>(3) {1, 2, 3};
array<int>^ arr2 = {1, 2, 3};
```

Visual Basic uses braces for arrays. It requires the last element number instead of the number of elements with the array declaration. With every .NET language, arrays begin with element number 0. This is also the same for Visual Basic. To make that clearer, Visual Basic 9 introduced the 0 to number expression with the array declaration. It always starts with 0; 0 to just makes this more readable.

Visual Basic also supports array initializers if the array is initialized with the New operator:

```
' Visual Basic
Dim arr1() To 2 As Integer ()
Dim arr2 As Integer() = New Integer() 0 To 2) {1, 2, 3};
```

F# offers different ways to initialize an array. Small arrays can be created by using [ and ] as opening and closing braces and specifying all elements separated by semicolons. A sequence expression such as the for in statement can be used to initialize elements in the array as done with arr2. arr3 is initialized with the zeroCreate type extension to the Array class to create and initialize 20 elements. Arrays can be accessed using an indexer. With slices it is possible to access a range from the array — arr2.[4 .. ] accesses all elements starting with the fifth element to the last:

```
// F#
let arr1 = [| 1; 2; 3 |]
let arr2 = [| for i in 1 .. 10 -> i |]
let arr3 : int array = Array.zeroCreate 20
printfn "%d" arr1.[0]
// array slice
arr2.[4 .. ]
```

# CONTROL STATEMENTS

Control statements define what code should run. C# defines the if and switch statements, and the conditional operator.

# if Statement

The C# if statement is the same as the C++/CLI version. Visual Basic uses If-Then/Else/End If instead of curly brackets:

```
// C# and C++/CLI
if (a == 3)
{
    // do this
}
else
{
    // do that
}
```

```
' Visual Basic
If a = 3 Then
    ' do this
Else
    ' do that
End If
```