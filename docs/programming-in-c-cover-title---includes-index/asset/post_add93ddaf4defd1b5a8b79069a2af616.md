

- 3. A pointer can be assigned or initialized with another pointer of the same type. However, it is not possible to assign a pointer of one type to a pointer of another type without explicit type casting.

> There is an exception to Rules 2 and 3. A pointer to any type of object can be assigned to a pointer of type void* but vice-versa is not true. A void pointer cannot be assigned to a pointer to a type without explicit type casting.

## 4.4.1.4 Arithmetic Operations (Pointer Arithmetic)

Arithmetic operations can be applied to pointers in a restricted form. When arithmetic operations are applied on pointers, the outcome of the operation is governed by pointer arithmetic. The pointer arithmetic rules are mentioned below.

### 4.4.1.4.1 Addition Operator

- 1. An addition of integer type can be added to an expression of pointer type. The result of such operation would have the same type as that of pointer type operand. If ptr is a pointer to an object, then ‘adding 1 to pointer’ (i.e. ptr+1) points to the next object. Similarly, ptr+1 would point to the i-th object beyond the one the ptr currently points to. This is shown in Table 4.1.

| S. No | Operator | Type of operand 1 | Type of operand 2 | Resultant type | Example | Initial value | Final value | How to determine? |
|---|---|---|---|---|---|---|---|---|
| 1. | Addition operator (+) | Pointer to type [1] | int | Pointer to type [1] | | | | Result = initial value of pointer + integer operand’s size (the reference type) |
| | Example1: | float* | int | float* | ptr=ptr+1 | ptr=2000 | 2004 | 2000+1*(4)=2004 as sizeof(float)=4 |
| | Example2: | int* | int | int* | ptr=ptr+5 | ptr=2000 | 2010 | 2000+5*(2)=2010, if sizeof(int)=2 |
| 2. | Addition operator (+) | Pointer | Pointer | Not allowed | | | | |

- 2. Addition of two pointers is not allowed.

- 3. The addition of a pointer and an integer is commutative, i.e. ptr+1 is same as 1+ptr.

### 4.4.1.4.2 Increment Operation

The increment operator can be applied to an operand of pointer type. Table 4.2 depicts the application of an increment operator to an operand of a pointer type.

1 Refer Section 4.4.2 for a description on void pointer.

| S. No | Operator | Type of operand | Resultant type | Example | Initial values | Final values | How to determine? |
|---|---|---|---|---|---|---|---|
| 1. | Increment operator (++) | Pointer to type T | Pointer to type T | | | | Post-increment: Result=initial value of pointer Pre-increment: Result = initial value of pointer + sizeof (the reference type T) In both the cases: Value of pointer = Value of pointer + sizeof (the reference type T) |
| | Post-increment | float* | float* | ptr=ptr++ | ptr=? ptr=2000 | ptr=2000 ptr=2004 | |
| | Pre-increment | float* | float* | ptr=++ptr | ptr=? ptr=2000 | ptr=2004 ptr=2004 | |

### 4.4.1.4.3 Subtraction Operation

- 1. A pointer and an integer can be subtracted. The operation along with examples is shown in Table 4.3.

Table 4.3 | Subtraction operation on pointers

| S. No | Operator | Type of operand 1 | Type of operand 2 | Resultant type | Example | Initial value(s) | Final value | How to determine? |
|---|---|---|---|---|---|---|---|---|
| 1. | Subtraction operator (-) | Pointer to type T | int | Pointer to type T | | | | Result = initial value of pointer - integer operand * sizeof (the reference type T) |
| | Example1: | float* | int | float* | ptr=ptr-1 | ptr=2000 | 1996 | 2000-1*4=1996 as sizeof(float)=4 |
| | Example2: | int* | int | int* | ptr=ptr-5 | ptr=2000 | 1990 | 2000-5*2=1990, if sizeof(int)=2 |
| 2. | Subtraction operator (-) | Pointer to type T | Pointer to type T | int | | | | Result=(pointer1-operand2)/ sizeof (the reference type T) |
| | Example3: | float* | float* | int | a=p2-p1 | p1=2000 p2=2008 | 2 | (2008-2000)/ sizeof(float) = (2008-2000)/4=2 |

- 2. Subtraction of integer and pointer is not commutative, i.e. ptr-1 is not the same as 1-ptr. The operation 1-ptr is illegal.

- 3. Two pointers can also be subtracted. Pointer subtraction is meaningful only if both the pointers point to the elements of the same array. The result of the operation is the difference in subscripts of two array elements. The mentioned rule is described in Table 4.3 and is depicted in Figure 4.7.

Figure 4.7 | Pointer subtracted from a pointer

![](img/3d14756609e8eafda95ec23c7624d706_215_0.png)

### 4.4.1.4.4 Decrement Operation

The decrement operator can be applied to an operand of pointer type. Table 4.4 depicts the application of a decrement operator to an operand of pointer type.

| S.No | Operator | Type of operand | Resultant type | Example | Initial values | Final values | How to determine? |
|---|---|---|---|---|---|---|---|
| 1. | Decrement operator (-) | Pointer to type T | Pointer to type T | | | | Post-decrement: Result=initial value of pointer Pre-decrement: Result = initial value of pointer - sizeof (the reference type T) |
| | Post-decrement | float* | float* | ptr=ptr-- | ptr=? ptr=2000 | ptr=2000 ptr=1996 | In both the cases: Value of pointer = Value of pointer - sizeof (the reference type T) |
| | Pre-decrement | float* | float* | ptr=--ptr | ptr=? ptr=2000 | ptr=1996 ptr=1996 | |

### 4.4.1.5 Relational (Comparison) Operations

A pointer can be compared with a pointer of the same type or with zero. A comparison of pointers is meaningful only when they point to the elements of the same array. Table 4.5 depicts the comparison of pointers.

| S.No | Operator | Type of operand 1 | Type of operand 2 | Resultant type | Example | Initial values | Final value | How to determine? |
|---|---|---|---|---|---|---|---|---|
| 1. | Comparison operators (==, !=, <, >, <=, >=) | Pointer to type T | Pointer to type T | int (i.e. false or true) | | | | |
| | Example1: | float* | float* | int | r=p1==p2 | p1=2000 p2=2008 | 1 | |
| | Example2: | float* | float* | int | r=p1<p2 | p1=2000 p2=2008 | 1 | |
| | Example3: | float* | float* | int | r=p2>=p1 | p1=2000 p2=2008 | 1 | |
| | Example4: | float* | float* | int | r=p2==p1 | p1=2000 p2=2008 | 0 | |

![](img/3d14756609e8eafda95ec23c7624d706_216_0.png)

## 4.4.1.6 Illegal Pointer Operations

- The following operations on pointers are not allowed:
- 1. Addition of two pointers is not allowed.
- 2. Only integers can be added to pointers. It is not valid to add a float or a double value to a pointer.
- 3. Multiplication and division operators cannot be applied on pointers.
- 4. Bitwise operators cannot be applied on pointers.
- 5. A pointer of one type cannot be assigned to a pointer of another type (except void*) without explicit type casting.
- 6. A pointer variable cannot be assigned a non-address value (except zero).

The pointer arithmetic discussed above is not applicable to void pointers. However, what actually are void pointers?

## 4.4.2 void pointer

void is one of the basic data types available in C language. void means nothing or not known. It is not possible to create an object of type void. For example, the following declaration statement is not valid and leads to ‘Size of var unknown or zero’ compilation error.
void var;

Although an object of type void cannot be created, it is possible to create a pointer to void. Such a pointer is known as a **void pointer** and has type `void*`. void pointer is a generic pointer and can point to any type of object. Figure 4.8 depicts the mentioned fact.

![](img/3d14756609e8eafda95ec23c7624d706_216_1.png)

Figure 4.8 | void pointer

### 4.4.2.1 Operations on void Pointer

- The following operations on void pointer are allowed:
- 1. A pointer to any type of object can be assigned to a void pointer. This is a standard conversion and the compiler will do it implicitly without any explicit type casting. This is shown in Program 4-11.

