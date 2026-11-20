
the computer memory and the memory space is assigned to it. The memory space of a structure variable depends on the member data of a structure. A structure variable contains all the member data and all the member functions of a structure. The structure variables can be declared either at the time of the structure declaration or later within the body of any other function or any block. At the time of a structure declaration the structure variables can be declared at the end of the structure after the closing brace and before the final semicolon. Following is the general declaration of the structure variables at the time of the structure declaration:

```
struct Structure_name
{
Datatype member_data_1;
Datatype member_data_2;
...
Datatype member_data_n;
} Variable1, Variable2, Variable3, ..., Variable n;
```

Now if we want to declare structure variables after the structure declaration within the body of any function or any block then the following general declaration is used:

```
struct Structure_name Variable1, Variable2, Variable3, ..., Variable n;
```

When we declare a structure variable then a memory location is reserved for that variable and a memory address is assigned to it. Each structure variable has a separate memory location and each structure variable stores data to its own memory location. When structure variables are declared at the time of the structure declaration at the top of the program then they are called global structure variables. We can use global structure variables anywhere in the program while when structure variables are declared after the structure declaration within the body of any function or a block then they are called local structure variables. The local structure variables are local to the function or block in which they are declared. We cannot use local structure variables outside from that function or block in which they are declared. Following is a simple structure that stores the data of a student record:

```
struct student
{
char names[10]; //Students name
char fnames[10]; //Fathers name
int marks; //Students marks
float percentage; //Students percentage
long phone; //Students phone number
} st1;
```

In the above declaration we declared a structure student. The structure student is a structure that stores data of the students. A structure variable is used to send data to the structure. A single structure variable sends or stores a single data or record in a structure therefore the above structure can store the data of a single student because in the above declaration we declared only a single structure variable st1. If we want to store the record of the two students then we will declare two structure variables and if we want to store the record of the three students then we will declare three structure variables and so on, but it is not an efficient way because if we want to store the record of 100 or 1000 or above students then it is very difficult to create 1000 or more variables, it will create a big ambiguity and also we cannot handle very large amount of variables. To reduce this difficulty and complexity we declare an array of type structure called array of structure.

## Array of Structure

An array is the collection of different values of the same data type stored in the contiguous memory locations and they are arranged in the form of rows and columns like a table. The entire array is represented by a single name and it is declared by a single data type. An array of a structure is an array like an ordinary array but the main difference is that each index of an ordinary array contains a single attribute and each index of an ordinary array stores the data of a single attribute at a time while each index of an array of a structure contains two or more attributes that store the data of the two or more attributes at a time. The attributes means the member data and the member functions of a structure. When we declare an array of a structure then all the member data and all the member functions of that structure becomes the attributes of the each index of an array we declared. An array of a structure is actually the combination of two or more structure variables under a single name. Each index of an array of a structure contains all the members of a structure. A separate memory location is assigned to each index of an array of a structure. A single record is stored in a single index of an array of a structure. The following general declaration is used to declare an array of a structure that stores the record of 100 students:

```
struct student
{
 char names[10]; //Students name
 char fnames[10]; //Fathers name
 int marks; //Student marks
 float percentage; //Students percentage
 long phone; //Students phone number
 } st[100];
```

In the above declaration we declared an array of structure st having size 100. The above array st can store the record of the 100 students because its size is 100. The array st stores the record of a single student in a separate memory location because each index of an array has its own memory location. Now if we want to store the record of the 1000 students then we declare an array of size 1000 and so on. To declare a local array of structure the following statement is used:

```
struct student st[100];
```

## Memory Representation of Structure

When we declare a variable of type structure then a memory location is assigned to it. The size of the memory location depends on the nature of the structure. If the member data of a structure increases then the size of its variables increase. For example consider the following structure declaration:

```
struct test
{
    int x;
    float y;
} var1, var2, var3;
```

The above structure contains two member data. The first member data is an integer variable x and the second member data is a float variable y. The size of this structure is 8 bytes in the memory because this structure has two ordinary variables, one variable is an int that occupies 4 bytes memory space, and the second variable is a float that occupies 4 bytes memory space. We declared three structure variables var1, var2, and var3. A separate memory location is reserved for each structure variable. The size of each structure variable is 8 bytes because each structure variable contains two members of the structure, one member is an integer variable that occupies 4 bytes memory space, and the second member is a float variable that also occupies 4 bytes memory space. Therefore, total 24 bytes memory space is reserved for the above three structure variables:

| Memory space of var1 | Memory space of var2 | Memory space of var3 |
|---|---|---|
| x, y | x, y | x, y |
| var1.x, var1.y | var2.x, var2.y | var3.x, var3.y |
| 8 Bytes | 8 Bytes | 8 Bytes |

Now consider the following structure declaration:

```
struct distance
{
    float width;
    float height;
};
struct distance var[5];
```

In the above structure declaration we declared a structure distance. This structure has two member data. The size of this structure is total 8 bytes in the memory because this structure contains two ordinary variables of type float and each float variable occupies 4 bytes memory space. We declared an array of structure var from the above structure distance. The size of the array is 5 that stores five records. The size of each index of array is 8 bytes because the structure contains two float variables and a float variable occupies 4 bytes memory space therefore, total 40 bytes memory space will be reserved for the above declared array of structure var.

## Initialization of Structure Member Data

Initialization means how to access the structure member data and how to store the data in a structure. We can initialize the structure member data by the following two ways:

- a) Initialization of member data at the time of structure declaration.
- b) Initialization of member data after the structure declaration.

The second method is mostly used to initialize the structure member data because we do not know the structure data when we declare a structure. To initialize the structure member data after the structure declaration within the body of any function, we use a dot operator (.). The dot operator is used to initialize the individual attributes of structure variables. Following is the general syntax of using a dot operator to initialize the structure member data:

```
Structure_variable_name . Structure_member_name
```

The dot operator is used between the structure variable name and the structure member name we want to initialize. The structure variable name is written before the dot operator while the member name is written after the dot operator. The following example shows initialization of member data at the time of the structure declaration:
