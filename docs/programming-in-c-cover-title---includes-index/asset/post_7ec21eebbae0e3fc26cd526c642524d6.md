
The structure member c of the structure type struct type2 can start from any byte boundary. The structure member a can only start from a storage boundary that has an address, which is multiple of 4, i.e. size of type long. Hence, the structure member a cannot start from the memory location 2400, since it is not multiple of 4. It can be placed at memory address 2404 and thus there are 3 padding bytes in between the member c and a. The structure member b can start from memory location 2408, since the memory address is a multiple of 2, i.e. size of type short. The compiler also places 2 padding bytes after the member b because it wants to ensure the alignment constraints on the next structure object, if there is any. Suppose the compiler does not pad at the end and the member c of the next structure object starts from the memory location 2410. It is a valid start location for the member c since it is of char type. Then, the compiler places 3 padding bytes as it did in the previous object and places the member a at the memory location 2414. However, the memory address 2414 is not divisible by 4, i.e. size of the member a. Hence, it is not a valid start location for the member a. Thus, the compiler cannot enforce alignment constraints by starting the second structure object from the memory location 2410. Now, suppose the compiler places 2 bytes at the end of the first structure object and starts placing the members of the next structure object from the memory location 2412. The member c of the second structure object is placed at the memory location 2412. There will be 3 padding bytes in between the structure members c and a and the memory starts from the memory location 2416. It is a valid start location for the member a, since the address is divisible by 4. Thus, the compiler is able to enforce alignment constraints.

Thus, if the members of the structure objects are machine-word boundary aligned, an object of the structure type struct type1 will take 8 bytes while an object of the structure type struct type2 will take 12 bytes. If the members of the structure objects are byte aligned, objects of both the types struct type1 and struct type2 will take the same number of bytes because in byte alignment there is no padding.

## 12. Some of the precious memory space can be saved if the members of a structure type are judiciously arranged. Would the compiler do this task for me and rearrange the members of the defined structure type in a manner that requires less padding?

No, the members of a structure object are always stored in the order in which they are declared in the structure-type definition. The compiler will never reorder them to improve the alignment and save padding.

## 13. Is the following definition of the structure type syntactically correct?

```
struct car
{
char* make;
char* model;
enum color colour;
};
enum color {red, green, blue};
```

No, the given definition of the structure type struct car is erroneous. The scope of the enumeration tags begins just after the appearance of the tag in a type specifier that declares the tag (i.e. enumeration tags cannot be used before they are defined). Thus, the usage of the enumeration tag color in the declaration-list of the struct car leads to the compilation error "color" must be a previously defined enumeration tag". The code can be rectified by defining enumeration type enum color before the definition of the structure type struct car.

## 14. Is the following piece of code syntactically correct? If yes, what would its output be?

```
struct complex
{
int re;
int im;
};
struct complex con(struct complex);
main()
{
    struct complex num={2,3};
    printf("After conjugation, the real and imaginary parts are %d and %d",con(num).re,con(num).im);
}
struct complex con(struct complex num)
{
    num.im=-num.im;
    return num;
}
```

Yes, the given piece of code is syntactically correct and on execution outputs:
After conjugation, the real and imaginary parts are 2 and -3

If f is a function returning a structure or a union, and x is a member of that structure or union,
then f().x is a valid expression. Thus, con(num).re and con(num).im are valid expressions and evaluates
to 2 and -3, respectively.

## 15. Like array name and function name, does a structure name point to the base address of the structure?
No, like array name and function name (i.e. function designator), the structure name does not point
to the base address of the structure. A structure name refers to the entire structure.

## 16. Like for arrays, can it be said with certainty that the members of a structure object are stored in contiguous
memory locations?
No, like arrays it cannot be said with certainty that the members of a structure object are stored
in contiguous memory locations. Members of a structure object may have padding in between.

## 17. Given the following type definition and object declarations:
```
struct t {
    int i;
    const int ci;
};
struct t t;
const struct t ct;
```
What would be the type of the following expressions?
1. t.i
2. t.ci
3. ct.i
4. ct.ci

- 1. t.i int
- 2. t.ci const int
- 3. ct.i const int
- 4. ct.ci const int

## 18. Why does the equality operator (==), inequality operator (!=) and other relational operators not work on
structures?
The equality operator, inequality operator and relational operators do not work on structures
because there is no way for a compiler to implement structure comparison. A simple byte-by-
byte comparison would fail while comparing the random bits present in the internal packing.

A member-by-member comparison might require unacceptable amounts of repetitive code for large structures. Also, any compiler-generated comparison would not compare the members appropriately in all cases, e.g. the members of the type char* should be compared with the strcmp function instead of being compared by equality (==) operator.

Backward Reference: Refer Section 9.2.3.1.5 for more details.

Forward Reference: Refer Question numbers 40 and 41 and their answers.

## 19. How can I find the byte offset of a member within a structure?

The byte offset of a member within a structure can be found by using offsetof macro defined in the header file stddef.h. The offsetof macro accepts the name of the structure type as the first argument and the name of member whose offset is to be found as the second argument. It returns the byte offset of the member as an integer value. The following piece of code illustrates the use of the offsetof macro to find the offset of a member:

```
#include<stdio.h>
struct type
{
char a;
int b;
char c;
float d;
};
main()
{
printf("The offset of member a is %d\n",offsetof(struct type,a));
printf("The offset of member b is %d\n",offsetof(struct type,b));
printf("The offset of member c is %d\n",offsetof(struct type,c));
printf("The offset of member d is %d\n",offsetof(struct type,d));
}
```

The mentioned piece of code on execution using Borland Turbo C 3.0/4.5 outputs:

- The offset of member a is 0
- The offset of member b is 1
- The offset of member c is 3
- The offset of member d is 4

The important points about the usage of the offsetof macro are as follows:

- 1. The output of the offsetof macro depends upon how the structure members are aligned (i.e. byte aligned or machine-word boundary aligned). Make the structure members machine-word boundary aligned in the above-mentioned code by using #pragma option -a and then re-execute the above-mentioned code and look at the output.

- 2. If the macro is not previously defined, define it as:

```
#define offsetof(s_name, m_name) (size_t)(&(((s_name *)0)->m_name))
```

## 20. How is the declaration struct type { ...... } different from typedef struct { ...... } type?

The differences between the two declaration statements are as follows:

| struct type {...}; | typedef struct {...} type; |
|---|---|
| 1. This declaration statement declares a structure tag name (i.e. type) | 1. This declaration statement declares a typedef name (i.e. an alias name) |
| 2. The keyword type is to be used while declaring objects of the defined type (e.g. structure type objects) | 2. The objects can be declared just by using the typedef name (e.g. type objects). There is no need to use the keyword struct |
| 3. The requirement of using the keyword struct to declare the instances of the defined structure type is a bit inconvenient | 3. This form of declaration is slightly more abstract. For example, from the declaration statement objects, the user does not come to know that type refers to a structure type as the keyword struct is not used |

## 21. I have heard that a structure can have a pointer to itself but the mentioned piece of code is not working and is giving a compilation error. Why?

```
typedef struct
{
    int data;
    NODE* link;
} NODE;
```

The storage class specifier typedef creates a new name (i.e. an alias name) for a type. We can define a new structure type and create a typedef name (i.e. alias name) for it at the same time. However, a typedef name cannot be used until it is defined. In the given question, the typedef name NODE is used before it is defined. This leads to a compilation error. There are two ways to rectify this problem:

- 1. Instead of defining an unnamed type, define a named type by giving a tag name to the structure (e.g. struct node). Then declare the field link as struct node* link. The rectified code is mentioned below:

```
typedef struct node
{
    int data;
    struct node* link;
} NODE;
```

- 2. Disentangle the typedef definition from the structure definition and place it before the structure definition as shown below:

```
typedef struct node NODE;
struct node
{
    int data;
    NODE* link;
};
```

## 22. Is the definition of the following union type syntactically correct? If yes, what would be the size of an object of the following union type?

```
union numbers
{
    struct { char a[10] } one;
    struct { int a[10] } two;
    struct { float a[10] } three;
};
```
