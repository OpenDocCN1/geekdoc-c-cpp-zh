

```c
printf("Name:%s\nbirthdate:%s\nguardian:%s\n",
 emp[i].name, emp[i].birthdate, emp[i].u.husband);
 }
}
```

```
Result of program
Name:SITA
birthdate:19/11/1958
guardian:RAM
```

The employee details are given in the form of struct emp which also contains union for guardian. All the string variables have been given as pointers to char. The struct is defined as an array of size 2, and the initial values of emp[0] and emp[1] are assigned for each member. Next the data of employees whose basic equals 12000 are printed. Note how the union is handled. You will note that in such cases when only one of the three will be entered, there is no need to reserve memory for storing 3 variables. It is enough to store only one of them. Union provides a methodology for achieving this.

## ENUMERATED DATA TYPES

Remember we have been postponing discussion of this basic data type. We will discuss it now. The keyword for this data type is enum. We can define guardian as follows:

```
enum guardian
{
    father,
    husband,
    guardian
};
```

Note that there are no semicolons, but only a comma after the members except the last member. There is not even a comma after the last member. There is no conflict between both guardians. The top one is enum and the bottom one is a member of enum guardian. See the similarity between structure, union and enum. That is the reason the discussions on enum has been postponed. The enum variables can be declared as follows:

```
enum guardian, emp1, emp2, emp3;
```

This is similar to structures and unions. The first part is the declaration of the data type. The second part is the declaration of the variable.

The initial values can be assigned in a simpler manner as given below:

```
emp1 = husband;
emp2 = guardian;
emp3 = father;
```

We have to assign only those declared as part of the enum declaration. Assigning constants not declared will cause error. The compiler treats the enumerators given within the braces as constants. The first enumerator father will be treated as 0, the husband as 1 and the guardian as 2. Therefore it is strictly as per the natural order starting from 0.

## Enumerated Data Type as Structure Member

The enumerated data type is never used alone. It is used in conjunction with other data types. We can write a program using enum & struct. It is given below:

```
/*Example E15x3
enum within structure*/
#include <stdio.h>
int main()
{
    enum guardian
    {
        father,
        husband,
        relative
    };
    struct employee
    {
        char *name;
        float basic;
        char *birthdate;
        enum guardian guard;
    }emp[2];
    int i;
    emp[0].name="RAM";
    emp[0].basic= 20000.00;
    emp[0].birthdate= "19/11/1948";
    emp[0].guard= father;
    emp[1].name="SITA";
    emp[1].basic= 12000.00;
    emp[1].birthdate= "19/11/1958";
    emp[1].guard=husband;
    for(i=0;i<2;i++)
    {
        if( emp[i].basic ==12000)
        {
            printf("Name:%s\nbirthdate:%s\nguardian: %d\n",
            emp[i].name, emp[i].birthdate, emp[i].guard);
        }
    }
}
```

```
Result of program
Name:SITA
birthdate:19/11/1958
guardian: 1
```

The program clearly assigns the relationships between the employee and the guardian; enum guardian is the data type, and guard is a variable of this type.

However, when we are printing emp[i].guard, we are printing an integer. Hence 0, 1 or 2 will only be printed for the status, and this is a limitation. However, this can be overcome by modifying the program. The program modified with a switch statement is given below:

```
/*Example E15x4 expanding enum*/
#include <stdio.h>
int main()
{
 enum guardian
 {
 father,
 husband,
 relative };
 struct employee
 {
 char *name;
 float basic;
 char *birthdate;
 enum guardian guard;
 }emp[2];
 int i;
 emp[0].name="RAM";
 emp[0].basic= 20000.00;
 emp[0].birthdate= "19/11/1948";
 emp[0].guard= father;
 emp[1].name="SITA";
 emp[1].basic= 12000.00;
 emp[1].birthdate= "19/11/1958";
 emp[1].guard=husband;
 for(i=0;i<2;i++)
 {
 if (emp[i].basic ==12000)
 {
 printf("Name:%s\nbirthdate:%s\nguardian:",
 emp[i].name, emp[i].birthdate);
 switch(emp[i].guard)
 {
 case 0:printf("Father\n");
 break;
 case 1:printf("husband\n");
 break;
 case 2:printf("relative\n");
 break;
 }
 }
 }
}
```

Result of program
Name:SITA
birthdate:19/11/1958
guardian:husband

Even though the conversion of an integer to actual name is additional work, enum is a useful construct since it improves readability in addition to number of other advantages.

For instance, we can define boolean as follows:

```
enum boolean {
    false,
    true
};
```

Here “false” will contain an integer value 0 and true “1”. This can be used to assign values for “found” in our sorting programs. We can define found as follows after declaring boolean.

```
enum boolean found;
```

We have allowed the system to assign integer values to the members of enum, but we can also assign specific values to the various members of enum. When values are assigned, then it takes precedence over what the system assigns.

We can define boolean as

```
enum boolean
{   yes = 1,
    no = 0
};
```

This is similar to defining using #define. The #define equivalent for this will be

```
#define yes 1
#define no 0
```

Although #define and enum provide a way to associate symbolic names such as boolean with constants, there are difference between them. The differences are:

- (i) enum can generate values itself unlike #define where we have to specify the replacement constant.
- (ii) The compilers need not check the validity of what is stored in the enum variable, but the #define replacement constant will be checked for validity.
- (iii) It is possible to print out the values of enum variables in symbolic form, but this is not possible with #define. Anyway, either of them can be used depending on the context.

## TYPEDEF

The keyword typedef is used to create a new data type name. It does not really create a new type, but only gives a new name to an existing type.

For instance,

```
e.g. typedef long double LD;
    LD x , y;
```

Here long double is given a new name LD. Wherever LD appears, the compiler will take it as a long double.

e.g. typedef void (FN) (int , int) ;

Here FN represents a function with 2 integer arguments and returns nothing. This can be used for any other function having the same property, i.e., it passes two integer arguments and nothing is returned from the function. Later on in the same program we may declare

FN f1, f2; This serves as a declarator for f1 and f2, which are of the same type. The program below explains the concept.

```
/*Example E15x5*/
/*program to demonstrate calling
multiple functions*/
#include<stdio.h>
int main()
{
long nummul=0;
long num=0, rev=0, add_digit=0;
/*good practice to initialize all variables*/
typedef long FN (long);
FN reverse; /*see simplification*/
FN mult;
FN sum_digit;
printf("enter unsigned number\n");
scanf("%lu", &num);
if (num%2) /*&remainder 1*/
{
rev =reverse(num);
printf("\nnumber is odd\n");
printf("number entered=%lu\n number reversed=%lu\n", num,
rev);
}
else
{
nummul=mult(num);
printf("\nnumber is even\n");
printf("number=%lu\n its multiple=%lu\n", num, nummul);
if (num%3 ==0)
{
add_digit= sum_digit(num);
printf("\nnumber evenly divisible by 3\n");
printf("sum of digits =%lu", add_digit);
}
}
}
long reverse(long n)
{
long r=0;
while (n>0)
{
r=r*10+(n%10);
n=n/10;
}
return r;
}
long mult(long p)
{
long sq;
sq=2*p;
return sq;
}
long sum_digit(long num)
{
long sum=0;
while (num>0)
{
sum=sum+(num%10);
num=num/10;
}
return sum;
}
```

```
Result of program
enter unsigned number
234
number is even
number=234
its multiple=468
number evenly divisible by 3
sum of digits =9
```

In the union guardian declaration we can add the following:

```
typedef union guardian guardian UN;
UN u1, u2;
```

Here UN will be substituted by union guardian at the time of compilation. Thus the usage of typedef helps in reducing typing and considered to improve readability. This can be used to make short hand notations for the existing data types as well as user defined variables such as structures.

## Anonymous Structures and Unions

An anonymous struct or union is one that has neither a tag name nor a typedef name. This is a feature added by C11. It's useful for nesting aggregates, e.g., a union member of a struct. An example is given below to illustrate the concept. We have declared a structure with a name tag book with three structure members. One of them is an anonymous union with one member price. We are assigning value to the member of the union price and then printing.

```
//Example E15x6
#include<stdio.h>
int main()
{
struct book
```

