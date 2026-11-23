The + operator on vectors is defined so that it works in exactly the way it does for strings. If the character vectors v1 and v2 contain the values

| 'A' | 'B' | 'C' |
|---|---|---|
| 0 | 1 | 2 |

and

| 'D' | 'E' |
|---|---|
| 0 | 1 |

evaluating the expression v1 + v2 creates a new five-element vector, as follows:

| 'A' | 'B' | 'C' | 'D' | 'E' |
|---|---|---|---|---|
| 0 | 1 | 2 | 3 | 4 |

The += operator adds elements to the end of an existing vector and turns out to be even more useful, particularly when you need to initialize the contents of a vector. For example, you could declare and initialize the vectors v1 and v2 in this example using the following code:

```
```
Vector<char> v1;
Vector<char> v2;
v1 += 'A', 'B', 'C';
v2 += 'D', 'E';
```
```

# Representing two-dimensional structures

The type parameter used in the Vector class can be any C++ type and may itself be a parameterized type. In particular, you can create a two-dimensional structure by declaring a Vector whose base type is itself a Vector. The declaration

```
```
Vector< Vector<int> > sudoku(9, Vector<int>(9));
```
```

initializes the variable sudoku to a Vector of nine elements, each of which is itself a Vector of nine elements. The base type of the inner vector is int, and the base type of the outer vector is Vector<int>. The type of the whole assemblage is therefore

```
```
Vector< Vector<int> >
```
```

Although some C++ compilers have been extended so that the spaces are optional, this declaration adheres to the C++ standard by including spaces around the inner