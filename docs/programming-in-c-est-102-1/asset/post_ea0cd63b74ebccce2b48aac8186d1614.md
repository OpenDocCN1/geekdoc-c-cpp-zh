

void dispArrayelement(int a)
{
printf("The array element is %d \n", a);
}
```

### OUTPUT

```
The array element is 5
```

## 4.2.3.2 Passing a complete One-dimensional array to a function

To understand how this is done, let's write a function to find out average of all the elements of the array and print it.

We will only send in the name of the array as argument, which is nothing but the address of the starting element of the array, or we can say the starting memory address.

### Example 11: Passing a complete One-dimensional array to a function

```
#include<stdio.h>
float findAverage(int marks[]);
int main()
{
float avg;
int marks[] = {99, 90, 96, 93, 95};
avg = findAverage(marks);
printf("Average marks = %.2f\n", avg);
return 0;
}
float findAverage(int marks[])
{
int i, sum = 0;
float avg;
for (i = 0; i <= 4; i++)
{
sum = sum + marks[i];
}
avg = (sum / 5);
return avg;
}
```

### OUTPUT

Average marks = 94.00

## 4.2.2.3.3 Passing a Multi-dimensional array to a function

Here again, we will only pass the name of the array as argument.

### Example 12: Passing a Multi-dimensional array to a function

```
#include<stdio.h>
void displayArray(int arr[3][3]);
int main()
{
int arr[3][3], i, j;
printf("Please enter 9 numbers for the array: \n");
for (i = 0; i < 3; ++i)
{
for (j = 0; j < 3; ++j)
{
scanf("%d",&arr[i][j]);
}
}
displayArray(arr);
printf("\n");
return 0;
}
void displayArray(int arr[3][3])
{
int i, j;
printf("The complete array is: \n");
for (i = 0; i < 3; ++i)
{
printf("\n");
for (j = 0; j < 3; ++j)
{
printf("%d\t",arr[i][j]);
}
}
}
```

### OUTPUT

```
Please enter 9 numbers for the array:
1
2
3
4
5
6
7
8
9
The complete array is:
1 2 3
4 5 6
7 8 9
```

## 4.2.2.3.4 More Examples

### Example 13: Display the minimum number in an array.

```
#include<stdio.h>
int minarray(int arr[],int size);
int main()
{
int i=0,min=0;
int numbers[]={4,5,7,3,8,2};
min=minarray(numbers,6);
printf("minimum number is %d \n",min);
return 0;
}
int minarray(int arr[],int size)
{
int min=arr[0];
int i=0;
for(i=1;i<size;i++)
{
if(min>arr[i])
{
min=arr[i];
}
}
return min;
}
```

### OUTPUT

```
minimum number is 2
```

### Example 14: To sort the elements of an array in ascending order

```
#include<stdio.h>
void Bubble_Sort(int[]);
int main ()
{
int arr[10] = {10,9,7,101,23,44,12,78,34,23};
Bubble_Sort(arr);
return 0;
}
void Bubble_Sort(int a[])
{
int i, j, temp;
for(i = 0; i<10; i++)
{
for(j = i+1; j<10; j++)
{
if(a[j] < a[i])
{
temp = a[i];
a[i] = a[j];
a[j] = temp;
}
}
}
printf("Printing Sorted Element List ...\n");
for(i = 0; i<10; i++)
{
    printf("%d\n",a[i]);
}
}
```

### OUTPUT

```
Printing Sorted Element List ...
7
9
10
12
23
23
34
44
78
101
```

## 4.3 Working with functions continued...

## 4.3.1 C Structure

Structure is a user-defined datatype in C language which allows us to combine data of different types together. Structure helps to construct a complex data type which is more meaningful. It is somewhat similar to an Array, but an array holds data of similar type only. But structure on the other hand, can store data of any type, which is practical more useful.

**For example:** If I have to write a program to store Student information, which will have Student's name, age, branch, permanent address, father's name etc, which included string values, integer values etc, how can I use arrays for this problem, I will require something which can hold data of different types together.

In structure, data is stored in the form of **records**.

### 4.3.1.1 Defining a structure in C

Each member in the struct statement is a normal variable definition like int i; or float f; or some other valid variable definition and the struct tag is optional.

### Example 15: To declare the student structure

```
struct Student
{
 char name[25];
 int age;
 char branch[10];
 char gender;
};
```

Here struct Student declares a structure to hold the details of a student which consists of 4 data fields, namely name, age, branch and gender. These fields are called structure elements or members.

Each member can have different datatype, like in this case, name is an array of char type and age is of int type etc. Student is the name of the structure and is called as the structure tag.

### 4.3.1.2 Declaring Structure Variables

It is possible to declare variables of a structure, either along with structure definition or after the structure is defined. Structure variable declaration is similar to the declaration of any normal variable of any other datatype. Structure variables can be declared in following two ways:

- 1) Declaring Structure variables separately

```
struct Student
{
 char name[25];
 int age;
 char branch[10];
 char gender;
};
struct Student S1, S2; //declaring variables of struct Student
```

- 2) Declaring Structure variables with structure definition

```
struct Student
{
char name[25];
int age;
char branch[10];
char gender;
}S1, S2;
```

Note: Here S1 and S2 are variables of structure Student. However, this approach is not much recommended.

### 4.3.1.3 Accessing Structure Members

Structure members can be accessed and assigned values in a number of ways. Structure members have no meaning individually without the structure. In order to assign a value to any structure member, the member name must be linked with the structure variable using a dot ( . ) operator also called period or member access operator.

### Example 16: Declaring Structure variables separately

```
#include<stdio.h>
#include<string.h>
struct Student
{
    char name[25];
    int age;
    char branch[10];
    char gender[10];
};
int main()
{
    struct Student s1;
    s1.age = 18;
    strcpy(s1.name, "john");
    strcpy(s1.branch, "ECE");
    strcpy(s1.gender, "Male");
    printf("Name of Student 1 : %s\n", s1.name);
    printf("Gender of Student 1 : %s\n", s1.gender);
    printf("Age of Student 1 : %d\n", s1.age);
    printf("Branch of Student 1: %s\n", s1.branch);
    return 0;
}
```

### OUTPUT

```
Name of Student 1: john
Gender of Student 1: Male
Age of Student 1: 18
Branch of Student 1: ECE
```

### Example 17: Declaring Structure variables with structure definition

```
#include<stdio.h>
#include<string.h>
struct Student
{
char name[25];
int age;
char branch[10];
char gender[10];
}s1;
int main()
{
s1.age = 18;
strcpy(s1.name, "john");
strcpy(s1.branch, "ECE");
strcpy(s1.gender, "Male");
printf("Name of Student 1: %s\n", s1.name);
printf("Gender of Student 1: %s\n", s1.gender);
printf("Age of Student 1: %d\n", s1.age);
printf("Branch of Student 1: %s\n", s1.branch);
return 0;
}
```

### OUTPUT

```
Name of Student 1: john
Gender of Student 1: Male
Age of Student 1: 18
Branch of Student 1: ECE
```

We can also scanf() to give values to structure members through terminal.

```
scanf("%s", s1.name);
scanf("%d", &s1.age);
```

### 4.3.1.4 Structure Initialization

Like a variable of any other datatype, structure variable can also be initialized at compile time.

### Type1 initialization:

```
struct Patient
{
float height;
int weight;
int age;
};
struct Patient p1 = { 170, 73, 23 }; //initialization directly
```

### Type2 initialization:

```
struct Patient
{
float height;
int weight;
int age;
};
//initialization of each member separately
struct Patient p1;
p1.height = 170;
p1.weight = 73;
p1.age = 23;
```

### 4.3.1.5 Array of Structure

We can also declare an array of structure variables. in which each element of the array will represent a structure variable. Example: struct Student s[5];

The below program defines an array s of size 5. Each element of the array s is of type Student.

### Example 18:

```
#include<stdio.h>
struct Student
{
char name[10];
int roll;
};
struct Student s[5];
int i;
void Enquiry();
// main program
int main()
{
Enquiry();
return 0;
}
//function
void Enquiry()
{
for(i = 0; i < 3; i++)
{
printf("\nEnter record of Student No: %d \n", i+1);
printf("\nName:\t");
scanf("%s", s[i].name);
printf("\nEnter Roll number:\t");
scanf("%d", &s[i].roll);
}
for(i = 0; i < 3; i++)
{
printf("\nDisplaying Student No record: %d \n", i+1);
printf("\nStudent name is %s\n", s[i].name);
printf("\nRoll number is %d\n", s[i].roll);
}
}
```

