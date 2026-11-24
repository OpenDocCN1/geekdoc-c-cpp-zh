

```
const int *ptric; // ptric is pointer to an integer constant or constant integer
unsigned int *ptrui; // ptrui is pointer to an unsigned integer
```

- 3. Pointer variable declarations are read from the right side. The punctuator * is read as 'pointer to'. So the declaration statement int *ptr; is read as 'ptr is a pointer to an integer'.

The concept of pointer declaration is scalable. It is possible to declare a pointer to a variable, which itself is a pointer variable. Such a pointer is known as a 'pointer to a pointer'. The declaration statement int **pptr; declares a pointer to a pointer and is read as 'pptr is a pointer to a pointer to an integer'.

- 4. A pointer variable can hold the address of a variable or a function. In Figure 4.5(a) iptr is an integer pointer and holds the address of an integer variable a. In Figure 4.5(c) iptr is pointer to pointer to an integer and holds the address of an integer pointer iptr, which in turn holds the address of an integer variable val.

![](img/3d14756609e8eafda95ec23c7624d706_209_0.png)

- 5. Every pointer variable takes the same amount of memory space irrespective of whether it is a pointer to int, float, char or any other type. This fact is illustrated in the code segment given in Program 4-7.

| Line | Prog 4-7.c | Output window |
| :--- | :--- | :--- |
| 1 | //Size of pointer variables | Pointer to character takes 2 bytes |
| 2 | #include<stdio.h> | Pointer to integer takes 2 bytes |
| 3 | main() | Pointer to float takes 2 bytes |
| 4 | { | Remarks: |
| 5 | char *cptr; | The above output is the result of execution |
| 6 | int *iptr; | using Borland Turbo C 3.0 IDE |
| 7 | float *fptr; | In Borland Turbo C 4.5 or MS-VC++ 6.0 |
| 8 | printf("Pointer to character takes %d bytes\n",sizeof(cptr)); | each type of pointer variable takes 4 bytes |
| 9 | printf("Pointer to integer takes %d bytes\n",sizeof(iptr)); | |
| 10 | printf("Pointer to float takes %d bytes\n",sizeof(fptr)); | |
| 11 | } | |

Program 4-7 | A program to illustrate that a pointer to any type takes the same amount of memory space

- 6. The value of a pointer variable is printed with %p format specifier. Since the pointer variables hold addresses, which are unsigned integers, %u format specifier can also be used for printing pointer values. However, the use of %p format specifier is recommended over the use of %u format specifier.

> Forward Reference: Pointers to functions (Chapter 5).

## 4.4.1 Operations on Pointers

The operations allowed on pointers are as follows:

### 4.4.1.1 Referencing Operation

In referencing operation, a pointer variable is made to refer to an object. The reference to an object can be created with the help of a reference operator (i.e. &). The important points about the reference operator are as follows:

- 1. The reference operator, i.e. & is a unary operator and should appear on the left side of its operand.
- 2. The operand of the reference operator should be a variable of arithmetic type or pointer type. The operand of the reference operator can also be a function designator, i.e. name of a function.
- 3. The reference operator is also known as address-of operator.

The above-mentioned points are depicted in Figure 4.6.

```
float fval=12.5;    //<-- fval is a floating point variable initialized with 12.5
float *fptr;        //<-- fptr is a pointer to float type
fptr=&fval;         //<-- The address-of fval is assigned to fptr. fval is known as referenced object and fptr is known as referencing object and references fval

fptr 12.5
fval 8200
Address 8200 6000
```

Figure 4.6 | A float pointer referencing a float variable

> Integral and floating types are collectively called arithmetic types. A pointer type describes an object, whose value provides reference to an object of type I. I is a generic term and will be known as reference type. It can be int, float, char or any other type. A pointer type derived from the reference type I is called 'pointer to I'. The construction of a pointer type is called 'pointer-type derivation'.

> Forward Reference: Function designator, pointer to a function (Chapter 5).

### 4.4.1.2 Dereferencing a Pointer

The object pointed to or referenced by a pointer can be indirectly accessed by dereferencing the pointer. A dereferencing operation allows a pointer to be followed to the data object to which it points. A pointer can be dereferenced by using a dereference operator (i.e. *). The important points about the dereference operator are as follows:

- 1. The dereference operator (i.e. *) is a unary operator and should appear on the left side of its operand.
- 2. The operand of a dereference operator should be of pointer type.
- 3. The dereference operator is also known as indirection operator or value-at operator.

The code snippet in Program 4-8 illustrates the use of a dereference operator.

| Line | Prog 4-8.c | Memory | Output window |
| :--- | :--- | :--- | :--- |
| 1 | // Dereferencing pointers | | Value of i is 12 |
| 2 | #include<stdio.h> | iptr | Value by dereferencing iptr is 12 |
| 3 | main() | [2254] [12] | Value by dereferencing ptr is 12 |
| 4 | { | val | Value of iptr is 2407/2254 |
| 5 | int val=12; | [2250] [2254] | Value of ptr is 2407/2250 |
| 6 | int *iptr=&val; | ptr | Remarks: |
| 7 | int **ptr=&iptr; | [2246] | • The printed addresses are in the form of segment address: offset address |
| 8 | printf("Value by dereferencing iptr is %d\n",*iptr); | | • The segment address and the offset address are in the hexadecimal number system |
| 9 | printf("Value by dereferencing ptr is %d\n",**ptr); | | • If the memory is assumed to be analogous to a city, the segment address is analogous to a sector number and the offset address is analogous to a house number |
| 10 | printf("Value of iptr is %p\n",iptr); | | • The addresses that you get in the output may be different from the mentioned addresses as the memory allocation is purely random |
| 11 | printf("Value of ptr is %p\n",ptr); | | • value=12, ptr=2254 and iptr=2250 |
| 12 | printf("Value of iptr is %p\n",*ptr); | | • *iptr=value-at(iptr)=value-at(2254)=12 |
| 13 | } | | • **ptr=value-at(value-at(ptr))=value-at(value-at(2250))=value-at(2254)=12 |

Program 4-8 | A program to illustrate the dereferencing operation

### 4.4.1.3 Assigning to a Pointer

- 1. A pointer can be assigned or initialized with the address of an object. A pointer variable cannot hold a non-address value and thus can only be assigned or initialized with l-values. Program 4-9 illustrates this fact.

| Line | Prog 4-9.c | Memory contents | Output window |
| :--- | :--- | :--- | :--- |
| 1 | // Invalid assignment to pointer variable | ptr | Compilation error "Cannot convert int to int*" |
| 2 | #include<stdio.h> | Garbage | Reasons: |
| 3 | main() | 4000 | • Pointer variables can only hold addresses |
| 4 | { | | • A pointer variable ptr cannot hold an integer value val |
| 5 | int val=10; | | What to do? |
| 6 | int *ptr=val; | | • Initialize ptr with the address of variable val by writing &val and re-execute the code |
| 7 | printf("Value of variable is %d\n",val); | | |
| 8 | printf("Pointer holds %p\n", ptr); | | |
| 9 | } | | |

Program 4-9 | A program to illustrate that a pointer variable cannot hold a non-address value

There is an exception to this rule. The constant zero can be assigned to a pointer. For example, int *ptr=0; is valid. Assignment or initialization with zero makes the pointer a special pointer known as the **null pointer**§.

- 2. A pointer to a type cannot be initialized or assigned the address of an object of another type. Program 4-10 illustrates this fact.

| Line | Prog 4-10.c | Memory contents | Output window |
| :--- | :--- | :--- | :--- |
| 1 | // Invalid assignment to pointer variable | ptr | Compilation error "Cannot convert int* to float*" |
| 2 | #include<stdio.h> | 2000 | Reasons: |
| 3 | main() | 4000 | • Pointer variables can only be assigned address of an object of the same type |
| 4 | { | float pointer | • A pointer variable ptr (of type float*) cannot hold the address of an integer variable (i.e. int*) |
| 5 | int val=10; | A float pointer cannot point to an integer variable | What can be done? |
| 6 | float *ptr=val; | | • Explicitly type cast int* to float* by using type cast operator. Write float *ptr=(float*)&val; and then re-execute the code |
| 7 | printf("Value of variable is %d\n",val); | | Remark: |
| 8 | printf("Pointer holds %p\n", ptr); | | • Explicit type casting of pointers may give unexpected results and is not recommended |
| 9 | } | | |

Program 4-10 | A program to illustrate that a pointer to a type cannot be assigned address of an object of another type

