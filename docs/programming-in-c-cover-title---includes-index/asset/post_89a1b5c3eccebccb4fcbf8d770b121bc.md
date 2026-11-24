
![](img/3d14756609e8eafda95ec23c7624d706_201_0.png)

Figure 4.1 | (a) Character array; (b) integer array; (c) float array; (d) array of user-defined type

The important points about arrays are as follows:

- 1. An **array** is a collection of elements of the same data type. The data type of an element is called **element type**. For example, in Figure 4.1, the element type of `array1` is `char`, `array2` is `int`, `array3` is `float` and `array4` is user-defined type.
- 2. The individual elements of an array are not named. All the elements of an array share a common name, i.e. the **array name**. For example, in Figure 4.1 (a), all the elements of array, i.e. `'A'`, `'r'`, `'r'`, `'a'` and `'y'` have a common name, i.e. `array1`.
- 3. The individual elements of an array are distinguished and are referred to or accessed according to their positions in an array. The position of an element in an array is specified with an integer value known as **index** or **subscript**. Because arrays use indices or subscripts to access their elements, they are also known as **indexed variables** or **subscripted variables**.
- 4. The array index in C starts with 0, i.e. index of the first element of an array is 0.
- 5. The memory space required by an array can be computed as (**size of element type**) × (**Number of elements in an array**). For example, in Figure 4.1, `array1` takes 1×5, i.e. 5 bytes in the memory, `array2` takes 16 bytes (if an integer occupies 2 bytes), `array3` takes 32 bytes and `array4` takes 15 bytes (if an integer takes 2 bytes) in the memory.
- 6. Arrays are always stored in contiguous (i.e. continuous) memory locations. For example, in Figure 4.1, if the first element of `array1` is stored at memory location 2000, then the successive elements of the array will be stored at the memory locations 2001, 2002, 2003 and 2004. In case of `array2`, if the first element is stored at memory locations 2000-2001, the next elements will be stored at the memory locations 2002-2003, 2004-2005, and so on.

> Data structure is a logical representation of data. It provides systematic mechanisms for storage, retrieval and manipulation of data. Examples of data structures are: arrays, stacks, queues, linked lists, trees, etc.

> Forward Reference: User-defined data types (Chapter 9).

In general, arrays are classified as:

- 1. Single-dimensional arrays
- 2. Multi-dimensional arrays

## 4.3 Single-dimensional Arrays

A single-dimensional or one-dimensional array consists of a fixed number of elements of the same data type organized as a simple linear sequence. The elements of a single-dimensional array can be accessed by using a single subscript, thus they are also known as single-subscripted variables. The other common names of single-dimensional arrays are linear arrays and vectors. Single-dimensional arrays are shown in Figure 4.2.

![](img/3d14756609e8eafda95ec23c7624d706_202_0.png)

Figure 4.2 | Single-dimensional arrays

There are two aspects of working with arrays:

- 1. Declaration (i.e. creation) of array
- 2. Usage (i.e. storing or referring elements) of array

### 4.3.1 Declaration of a Single-dimensional Array

The general form of a single-dimensional array declaration is:

```
<storage_class_specifier> <type_qualifier><type_mod_type_specifier identifier>[<size_specifier>]<=initialization_list,...>;
```

> Forward Reference: Storage class specifier (Chapter 7).

The important points about a single-dimensional array declaration are as follows:

- 1. The terms enclosed within angular brackets (i.e. <> ) are optional and might not be present in a declaration statement. The terms shown in bold are the mandatory parts of a single-dimensional array declaration.
- 2. A single-dimensional array declaration consists of a type specifier (i.e. element type), an identifier (i.e. name of array) and a size specifier (i.e. number of elements in the array) enclosed within square brackets (i.e. []). The following declarations of single-dimensional arrays are valid:

```
int array[8];     //<==array is an array of 8 integers      (Integer array)
float array[2][5]; //<==array2 is an array of 5 floating point numbers (Floating point array)
char array[3][6]; //<==array3 is an array of 6 characters   (Character array)
```

- 3. The size specifier specifies the number of elements in an array. The syntactic rules about the size specifier are as follows:

- a. It should be a compile time constant expression of integral type.

Reasons:
i. The memory space to an array is allocated at the compile time. The memory requirement of an array depends upon its element type and the number of elements (i.e. size) in it. Hence, the size of an array must be known at the compile time so that memory can be allocated to it.
ii. The size of an array cannot be expanded or squeezed at the run-time. Thus, size must be a constant expression so that it cannot be changed at the run-time.

The following declarations of single-dimensional arrays are valid:

```
int array[3+5]; //<==3+5 is a compile time constant expression of int type
float array[2*size]; //<==where size is a qualified constant of integral type
char array[3][size]; //<==where size is a symbolic constant of integral type
```

The following declarations of single-dimensional arrays are not valid:

```
int array[j]; //<== j is a variable and not a constant
int array[3.5]; //<==It is not possible to create an array of 3.5 locations
```

- b. It should be greater than or equal to one.

Reason: It is not possible to create an array of size zero, i.e. having no element.
It is allowed to create an array of size 1, i.e. having only one element. Array of size 1 is like a simple variable and does not provide any significant advantage.

The following declarations of single-dimensional arrays are not valid:

```
int array[-1]; //<== It is not possible to create an array of -1 locations
char array[2][0]; //<== It is not possible to create an array of 0 locations
```

- c. The size specifier is mandatory if an array is not explicitly initialized, i.e. if an initialization list is not present.

Reason: If an initialization list is present, it is possible to determine the size of array from the number of initializers in the initialization list. In that case, the size specification becomes optional.

The following declaration of a single-dimensional array is not valid:

```
int array[]; //<==Here, it is not possible to determine the size of array
             //<== Hence, the amount of memory to be allocated cannot
             //<== be determined
```

- 4. Initializing elements of a single-dimensional array: Like variables can be initialized, similarly the elements of an array can also be initialized. The syntactic rules about the initialization of array elements are as follows:

- a. The elements of an array can be initialized by using an initialization list. An initialization list is a comma-separated list of initializers enclosed within braces.

- b. An initializer is an expression that determines the initial value of an element of the array.

- c. If the type of initializers is not the same as the element type of an array, implicit type casting will be done, if the types are compatible. If types are not compatible, there will be a compilation error. The code segment in Program 4-2 illustrates this fact.

| Line | Prog 4-2.c | Output window |
|---|---|---|
| 1 | //Initializers of compatible but different types | Elements of arrays are initialized with |
| 2 | #include<stdio.h> | arr1: 2 4 6 |
| 3 | main() | arr2: 65.000000 66.000000 67.000000 |
| 4 | { | |
| 5 | int arr1[]={2,3,4, 6,9}; | |
| 6 | float arr2[]={'A','B','C'}; | |
| 7 | printf("Elements of arrays are initialized with\n"); | |
| 8 | printf("arr1: %d %d %d\n",arr1[0],arr1[1],arr1[2]); | |
| 9 | printf("arr2: %f %f %f\n",arr2[0],arr2[1],arr2[2]); | |
| 10 | } | Remarks:<br>• The element types of the arrays are different from the types of initializers but the types are compatible<br>• float initializers are demoted and then elements of arr1 are initialized<br>• char initializers are promoted before initializing the elements of arr2. ASCII values of characters are used |

Program 4-2 | A program to illustrate that the initializer's type can be different from the element type of an array

- d. The number of initializers in the initialization list should be less than or at most equal to the value of size specifier, if it is present.

The following declarations of single-dimensional arrays are valid:

```
int array1[]={1,2,3,4,5}; /* <- Initialization list {1,2,3,4,5} present
int array2[]={2*a+3,5}; /* <- Initializers are 2*a+3 and a*5, where a is an int variable
char array3[6]={'X','Y','r','f','a','y'}; /* <- Number of initializers is less than the value of size specifier
```

The following declaration of a single-dimensional array is not valid:

```
int array[2]={1,2,3,4,5}; /* <- Number of initializers cannot be more than the value of size specifier
```

- e. If the number of initializers in the initialization list is less than the value of the size specifier, the leading array locations (i.e. occurring first) equal to the number of initializers get initialized with the values of initializers. The rest of the array locations get initialized to 0 (if it is an integer array), 0.0 (in case of floating point array) and '\0' (i.e. null character, if it is an array of character type). The above-mentioned fact is shown in Figure 4.3.
