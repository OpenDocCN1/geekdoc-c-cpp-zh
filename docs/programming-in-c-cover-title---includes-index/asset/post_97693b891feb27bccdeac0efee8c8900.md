
- 70. The amount of the memory allocated to a union object is
  - a. The amount of memory necessary to contain its largest member
  - b. The amount of memory necessary to contain its smallest member
  - c. The sum of memory requirement of all of its members
  - d. None of these

- 71. Which member(s) of a union object can be initialized?
  - a. Only first member
  - b. Only last member
  - c. All members
  - d. None of these

- 72. An enumeration constant is of
  - a. char type
  - b. int type
  - c. float type
  - d. None of these

- 73. The width specifier of a bit field should be a
  - a. Variable
  - b. Constant
  - c. Compile time constant expression of integer type
  - d. None of these

- 74. The value of a constant expression specifying the width of a bit field cannot be
  - a. 0
  - b. 1
  - c. Greater than the number of bits available in an object of the type used in bit field
  - d. None of these

- 75. A bit-field of which of the following types cannot be created
  - a. int
  - b. unsigned int
  - c. char
  - d. float

## Outputs and Explanations to Code Snippets

### 31. Compilation error: "Undefined symbol 'book' in function main"

Explanation:
In C Language, it is not allowed to declare an object of the defined structure type by using its tag-name without using the keyword struct. Hence, the declaration statement book CBook; is erroneous and leads to the compilation error. To rectify the code, use the keyword struct in the declaration statement and write it as struct book CBook; or use the storage class specifier typedef to create book as an alias name for the structure type struct book.

### 32. Compilation error: "L-value required in function main"

Explanation:
Both the expressions CBook.title and CBook.author are of type char[20] (i.e. array type) and do not have an l-value. Hence, they cannot be placed on the left side of the assignment operator. Placement of these expressions on the left side of the assignment operator leads to the specified compilation error.

### 33. The power of positive attitude by P.Subramanyam is of 225.500000 rupees

Explanation:
The expressions CBook.title and CBook.author are of type char* and have l-values. Hence, they can be assigned the base addresses of the strings.

### 34. Compilation errors

- "Undefined structure 'engine'"
- "Undefined structure 'chassis'"
- "Size of the type is unknown or zero"

Explanation:
Structure tags have the scope that begins just after the appearance of the tag in a type specifier that declares the tag. The usage of the structure tag-names engine and chassis in the declaration-list of the structure type struct car leads to "Undefined structure 'engine'" and "Undefined structure 'chassis'" errors because the structure tags have not yet been defined. Also, a structure definition cannot contain a member of the incomplete type. A structure type is said to be incomplete until the closing brace of its declaration-list is encountered. An incomplete type lacks the information needed to determine the size of its object. Hence, the usage of incomplete type struct engine and struct chassis in the declaration-list of struct car leads to the "Size of the type is unknown" error. To rectify the code, define the structure type struct engine and struct chassis before the definition of the structure type struct car.

### 35. My car is lengthier than yours

Explanation:
It is allowed to define a structure type within another structure-type definition. Hence, the definitions of the structure types struct engine and struct chassis in the declaration-list of struct car are perfectly valid. Also, the members e and c are of the complete type because before their occurrence the closing brace of their respective structure types, i.e. struct engine and struct chassis has already been seen by the compiler. The length member of the object yours of the objects yourcar and mycar is initialized with the values 3200 and 3500, respectively. Hence, the expression yourcar.c.length-mycar.c.length evaluates to false and "My car is lengthier than yours" gets printed.

### 36. The size of type struct car is 28

The objects of type struct car will take 28 bytes of memory

Explanation:
The specified result is the result of the execution in Turbo C 4.5.

Backward Reference: Refer Section 9.2.3.1.4 to answer this question.

### 37. Compilation error

Explanation:
Since the structure definition does not reserve any memory space for the structure members, it is not possible to initialize the structure members during the structure definition. Hence, the initialization of the structure member manufacturer with the string literal "Maruti" during the structure definition is erroneous and leads to the compilation error.

### 38. Your car is MARUTI-DZIRE
My car is MARUTI-DZIRE

Explanation:
Suppose the structure object mycar gets allocated at the memory location 2000. The make and the model members of the structure object mycar are initialized with the string literals "Maruti" and "Dzire" (say located at memory locations 4000 and 6000, respectively). Thus, they point to the base addresses of the strings. Another structure object yourcar, say gets allocated at the memory location 8000. Since the structure object yourcar is initialized with the structure object mycar, all the members of mycar are copied one by one to the corresponding members of yourcar. Thus, the make and model members of the structure object yourcar also start pointing to the strings located at the memory locations 4000 and 6000, respectively. This is shown in the figure below:

![](img/3d14756609e8eafda95ec23c7624d706_629_0.png)

As the corresponding members of the structure objects mycar and yourcar point to the same memory locations (i.e. same strings), the changes made in the strings through yourcar.make and yourcar.model will also be available through mycar.make and mycar.model.

### 39. Compilation error 'Illegal structure operation in function main'

Explanation:
The use of the equality operators on the structures is not allowed. Hence, the expression mycar==yourcar is erroneous and leads to a compilation error.

Backward Reference: Refer Section 9.2.3.1.5 for more details.

### 40. We own different types of cars

Explanation:
Suppose the structure objects mycar and yourcar get allocated at the memory locations 2000 and 6400, respectively. The members of these structure objects point to the string literals as shown in the figure given below:

![](img/3d14756609e8eafda95ec23c7624d706_629_1.png)

The sub-expression mycar.make==yourcar.make compares the value 4000 with 8000 and hence evaluates to false. Similarly, the sub-expression mycar.model==yourcar.model also evaluates to false. Thus, the if expression evaluates to false and the printf statement present in the else body gets executed.

The specified code gives the unexpected output because the equality operator compares the pointers instead of the strings pointed to by the pointers.

### 41. Both of us own cars of same make and model

Explanation:
In the given code, the strcmp function is used to compare the strings pointed to by the pointers. Since the strings compare equal, the if expression evaluates to true and the printf statement present in the if body gets executed.

### 42. Compilation error

Explanation:
The tag-name of a structure is an identifier and must start with a letter or an underscore. 30points is not a valid identifier name and hence cannot form a structure tag-name.

### 43. The imaginary part is stored towards the right real part in the number object

Explanation:
If the objects pointed are the members of the same structure object, pointers to the structure members declared later compare greater than the pointers to the members declared earlier in the structure. Thus, ptr2>ptr1 evaluates to true.

### 44. The coordinates of origin are 7903,19125

Explanation:
Since the structure object origin is defined inside the body of the function main, it has local scope. Thus, its members will not be automatically initialized and will contain garbage values.

### 45. The coordinates of origin are 0,0

Explanation:
If the number of initializers in the initialization list is less than the number of structure members in a structure object, the leading structure members (equal to the number of initializers in the initialization list) are initialized with the initializers in the initialization list and the rest of the structure members will automatically be initialized with 0. Thus, in the given code, the member y of the structure object origin automatically gets initialized to 0.

### 46. The coordinates of origin are 0,0

Explanation:
If a structure object is declared with a storage class specifier, the properties resulting from the storage class specifier (except with respect to linkage) apply to all the members of the object. Thus, as the structure object origin is declared with the storage class specifier static, all the members of the structure object will automatically be initialized to 0.

### 47. 10 20 30

Explanation:
The code creates a linked list of three nodes. The data fields of the nodes are assigned the values 10, 20 and 30, respectively. The while loop is used to traverse the list and print the values of the data field.

### 48. Compilation error "Structure required on the left side of . in function main"

Explanation:
The dot operator has higher precedence than the dereference operator. Hence, the expression "cptr->ie is interpreted as *(cptr->ie). The dot operator on its left side expects a structure name. Since
