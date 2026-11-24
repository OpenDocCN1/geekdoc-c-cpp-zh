

- Zero for integer and floating point numbers.
- '\0' for characters and strings.

## 10.6 COPYING AND COMPARING STRUCTURE VARIABLES

Two variables of the same structure type can be copied the same way as ordinary variables. If person1 and person2 belong to the same structure, then the following statements are valid:

However, the statements such as person1 == person2, person1 != person2 are not permitted. C does not permit any logical operations on structure variables. In case we need to compare them, we may do so by comparing members individually.

Example 10.2 Write a program to illustrate the comparison of structure variables. The program shown in Fig. 10.2 illustrates how a structure variable can be copied into another of the same type. It also performs member-wise comparison to decide whether the structure variables are identical.

```c
struct class
{
    int number;
    char name[20];
    float marks;
};
main()
{
    int i;
    struct class student1 = {111, "Rao", 72.50};
    struct class student2 = {222, "Reddy", 67.00};
    struct class student3;
    student3 = student2;
    x = ((student3.number == student2.number) &&
         (student3.marks == student2.marks)) ? 1 : 0;
    if (x == 1)
        printf("\nstudent2 and student3 are same\n");
    printf("%d %s %f\n", student3.number,
           student3.name,
           student3.marks);
    else
        printf("\nstudent2 and student3 are different\n");
}
```

Output
student2 and student3 are same
222 Reddy 67.000000

Fig. 10.2 Comparing and copying structure variables

## Word Boundaries and Slack Bytes

Computer stores structures using the concept of "word boundary". The size of a word boundary is machine dependent. In a computer with two bytes word boundary, the members of a structure are stored left-aligned on the word boundary, as shown below. A character data takes one byte and an integer takes two bytes. One byte between them is left unoccupied. This unoccupied byte is known as the slack byte.

| 0 | 1 | 2 | 3 |
|---|---|---|---|
| <- char -> | | <- int -> | |
| | slack byte | | |

When we declare structure variables, each one of them may contain slack bytes and the values stored in such slack bytes are undefined. Due to this, even if the members of two variables are equal, their structures do not necessarily compare equal. C, therefore, does not permit comparison of structures. However, we can design our own function that could compare individual members to decide whether the structures are equal or not.

## 10.7 OPERATIONS ON INDIVIDUAL MEMBERS

As pointed out earlier, the individual members are identified using the member operator, the dot. A member with the dot operator along with its structure variable can be treated like any other variable name and therefore can be manipulated using expressions and operators. Consider the program in Fig. 10.2. We can perform the following operations:

```c
if (student1.number == 111)
    student1.marks += 10.00;
float sum = student1.marks + student2.marks;
student2.marks *= 0.5;
```

We can also apply increment and decrement operators to numeric type members. For example, the following statements are valid:

```c
student1.number++;
++student1.number;
```

The precedence of the member operator is higher than all arithmetic and relational operators and therefore no parentheses are required.

## Three Ways to Access Members

We have used the dot operator to access the members of structure variables. In fact, there are two other ways. Consider the following structure:

```c
typedef struct
{
    int x;
    int y;
} VECTOR;
VECTOR v, *ptr;
```

The identifier ptr is known as pointer that has been assigned the address of the structure variable v. Now, the members can be accessed in three ways:

- using dot notation: v.x
- using indirection notation: (*ptr).x
- using selection notation: ptr->x

The second and third methods will be considered in Chapter 11.

## 10.8 ARRAYS OF STRUCTURES

We use structures to describe the format of a number of related variables. For example, in analyzing the marks obtained by a class of students, we may use a template to describe student name and marks obtained in various subjects and then declare all the students as structure variables. In such cases, we may declare an array of structures, each element of the array representing a structure variable. For example:

```c
struct class student[100];
```

defines an array called student, that consists of 100 elements. Each element is defined to be of the type struct class. Consider the following declaration:

```c
struct marks
{
    int subject1;
    int subject2;
    int subject3;
};
main()
{
    struct marks student[3] =
    {
        {45, 68, 81},
        {75, 53, 69},
        {57, 36, 71}
    };
}
```

This declares the student as an array of three elements student[0], student[1], and student[2] and initializes their members as follows:

```c
student[0].subject1 = 45;
student[0].subject2 = 65;
......
student[2].subject3 = 71;
```

Note that the array is declared just as it would have been with any other array. Since student is an array, we use the usual array-accessing methods to access individual elements and then the structure operator to access members. Remember, each element of student array is a structure variable with three members.

An array of structures is stored inside the memory in the same way as a multi-dimensional array. The array student actually looks as shown in Fig. 10.3.

## Example 10.3

For the student array discussed above, write a program to calculate the subject-wise and student-wise totals and store them as a part of the structure.

The program is shown in Fig. 10.4. We have declared a four-member structure, the fourth one for keeping the student-totals. We have also declared an array total to keep the subject-totals and the grand-total. The grand-total is given by total.total. Note that a member name can be any valid C name and can be the same as an existing structure variable name. The linked name total.total represents the total member of the structure variable total.

![](img/acff8e5ea467309778ced9af87769659_169_0.png)

```c
struct marks
{
    int sub1;
    int sub2;
    int sub3;
    int total;
};
main()
{
    int i;
    struct marks student[3] = {{45,67,81,0},
                               {75,53,69,0},
                               {57,36,71,0}};
    for(i=0; i <= 2; ++i)
    {
        student[i].total = student[i].sub1 +
                           student[i].sub2 +
                           student[i].sub3;
    }
    total.sub1 = total.sub2 = student[0].sub1;
    total.sub2 = total.sub2 + student[1].sub2;
    total.sub3 = total.sub3 + student[1].sub3;
    total.total = total.total + student[i].total;
    printf("%s", "TOTAL\n");
    for(i=0; i <= 2; ++i)
        printf("%s%d", student[i].total);
    printf("%s", "SUBJECT");
    printf("\nGrand Total = %d\n", total.total);
}
```

Output
STUDENT TOTAL
Student[1] 193
Student[2] 197
Student[3] 164
SUBJECT TOTAL
Subject 1 177
Subject 2 156
Subject 3 221
Grand Total = 554

Fig. 10.4 Arrays of structures: Illustration of subscripted structure variables

## 10.9 ARRAYS WITHIN STRUCTURES

C permits the use of arrays as structure members. We have already used arrays of characters inside a structure. Similarly, we can use single-dimensional or multi-dimensional arrays of type int or float. For example, the following structure declaration is valid:

```c
struct marks
{
    int number;
    float subject[3];
} student[2];
```

Here, the member subject contains three elements, subject[0], subject[1] and subject[2]. These elements can be accessed using appropriate subscripts. For example, the name

```c
student[1].subject[2];
```

would refer to the marks obtained in the third subject by the second student.

> Example 10.4
> Rewrite the program of Example 10.3 using an array member to represent the three subjects.

The modified program is shown in Fig. 10.5. You may notice that the use of array name for subjects has simplified in code.

```c
Program
main()
{
    struct marks
    {
        int sub[3];
        int total;
    };
    struct marks student[3] =
    {
        {45, 67, 81, 0},
        {75, 53, 69, 0},
        {57, 36, 71, 0}
    };
    struct marks totals;
    int i, j;
    for(i = 0; i < 2; i++)
    {
        for(j = 0; j < 2; j++)
        {
            student[j].total += student[i].sub[j];
            totals.sub[j] += student[i].sub[j];
        }
        totals.total += student[i].total;
    }
    printf("\nSTUDENT TOTAL\n");
    for(i = 0; i < 2; i++)
    {
        printf("Student %d %d\n", i+1, student[i].total);
    }
    printf("\nSubject TOTAL\n");
    for(j = 0; j < 2; j++)
    {
        printf("Subject-%d %d\n", j+1, totals.sub[j]);
    }
    printf("\nGrand Total = %d\n", totals.total);
}
```

Output
STUDENT TOTAL
Student[1] 193
Student[2] 197
Student[3] 164
SUBJECT TOTAL
Student-1 177
Student-2 156
Student-3 221
Grand Total = 554

## Fig. 10.5 Use of subscripted members arrays in structures

## 10.10 STRUCTURES WITHIN STRUCTURES

Structures within a structure means nesting of structures. Nesting of structures is permitted in C. Let us consider the following structure defined to store information about the salary of employees.

```c
struct salary
{
    char name;
    char department;
    int basic_pay;
    int dearness_allowance;
    int house_rent_allowance;
    int city_allowance;
};
```

This structure defines name, department, basic pay and three kinds of allowances. We can group all the items related to allowance together and declare them under a substructure as shown below:

```c
struct salary
{
    char name;
    char department;
    struct
    {
        int dearness;
        int house_rent;
        int city;
    } allowance;
} employee;
```

The salary structure contains a member named allowance, which itself is a structure with three members. The members contained in the inner structure namely dearness, house_rent, and city can be referred to as:
employee.allowance.dearness
employee.allowance.house_rent
employee.allowance.city

An inner-most member in a nested structure can be accessed by chaining all the concerned structure variables (from outer-most to inner-most) with the member using dot operator. The following are invalid:

```c
employee.allowance (actual member is missing)
```

```c
employee.house_rent (inner structure variable is missing)
```

An inner structure can have more than one variable. The following form of declaration is legal:

