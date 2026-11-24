
## Structures

## 16.1 How to Define

### Motivation

An array allows us to store related information, of the same type, in the same variable, so to speak. However, sometimes related information doesn't all have the same type. Consider storing information about an employee. We might like to store their first and last name, their ID number and their hourly salary, for example. The first two pieces of information should be stored in strings, the third in an integer and the last in a double. A single array cannot meet these needs.

For this reason, C allows the programmer to define their own type. It's impossible for the inventors of C to predict all the different types of data that programmers might want to store. Thus, C just provides very basic types like int, double and char, and allows the programmer to build their own types as a composition of the basic types built into the language. The way in which C allows the programmer to define their own type is through structs.

### Struct Definition

In defining your own type, you need to think about what sort of information needs to be stored in a variable of that type. Using our employee example, we'd have four separate pieces of information. In defining a struct to store an employee, we'd have to specify the type of each of these components and give each a variable name. The general syntax to declare a struct is as follows:

```c
struct <struct_name> {
    <type1> <var1>;
    <type2> <var2>;
    <type3> <var3>;
    ...
    <typen> <varn>;
};
```

Typically, this definition would be included near the top of the file, right after any #includes and #defines, before any function prototypes. (The reason for this is that the function prototypes might reference the struct.) For our employee example, the following could be done:

```c
struct employee {
    char first[30];
    char last[30];
    int ID;
    double hourlypay;
};
```

### How to Access Components of a Struct Variable

Once a struct is declared, declaring a variable of the type of the struct is straightforward. For example, if we wanted to create variable of type struct employee, we could do the following:

```c
struct employee worker;
```

After this line of code executes, here is a picture of what gets allocated:

![](img/bbbd8c71a6bd5bba7787e429c04163d6_444_0.png)

To access any of these components, the dot operator must be used. In particular, we simply use the variable name, followed by the dot, followed by the component we want to access. Here is how we can set the ID of worker to 526:

```c
worker.ID = 526;
```

Similarly, consider executing these three statements to initialize this struct variable:

```c
strcpy(worker.first, "John");
strcpy(worker.last, "Stevens");
worker.hourlypay = 10.50;
```

After these four statements, our picture is as follows:

![](img/bbbd8c71a6bd5bba7787e429c04163d6_444_1.png)

Of course, if we wanted to access an individual character in either the string first or last, we could simply use an expression of the format worker.first[x], where x was an expression that evaluated to an integer.

### Use of typedef for Structs

Since one can argue that writing the word struct is redundant in some sense, we can use the typedef command to give an alternate name to the struct. For example, if we wanted to type `employee_t` instead of `struct employee` whenever we declare a variable of that type, we can change our initial struct definition as follows:

```c
typedef struct {
    char first[30];
    char last[30];
    int ID;
    double hourlypay;
} employee_t;
```

### Simple Example Program

In the following example, we'll create a program that has two employees. One will be set from the beginning and the other will have its information read in from the user. The program will then simply state the employee who makes more money (per hour).

In the example, pay attention to how information is read into the second variable. In particular, nothing fancy is done. The expressions

```c
person2.first
person2.last
&person2.ID
&person2.hourlypay
```

all refer to the memory addresses that the information entered by the user has to be read into.

Also, once the information is read in, we access it the exact same way, as shown in the following if statement:

```c
if (person1.hourlypay > person2.hourlypay)
```

For simplicity's sake, the case that the two pay rates are equal is not considered by this program.

```c
#include <stdio.h>

typedef struct {
    char first[30];
    char last[30];
    int ID;
    double hourlypay;
} employee_t;

int main() {
    employee_t person1, person2;

    strcpy(person1.first, "Jason");
    strcpy(person1.last, "Smith");
    person1.ID = 17;
    person1.hourlypay = 9.50;

    printf("What is your name, first followed by last?\n");
    scanf("%s%s", person2.first, person2.last);
    printf("What is your ID number?\n");
    scanf("%d", &person2.ID);
    printf("What is your hourly pay?\n");
    scanf("%lf", &person2.hourlypay);

    if (person1.hourlypay > person2.hourlypay)
        printf("%s %s gets paid more.\n", person1.first,
               person1.last);
    else
        printf("%s %s gets paid more.\n", person2.first,
               person2.last);

    return 0;
}
```

## 16.2 How to Pass a Struct into a Function

### Pass by Value

The syntax for pass by value works as you might imagine it. You simply list the formal parameter with the type followed by the formal parameter name. For example, a function that prints out a struct employee might look like the following:

```c
void print(employee_t worker) {
    printf("%d %s %s, hourly pay = $%.2f\n", worker.ID,
           worker.first, worker.last,
           worker.hourlypay);
}
```

When this function is called, all that needs to be placed for the actual parameter is the appropriate struct variable.

Let's trace through a situation where we call this function from main. Consider the following segment of code (in main):

```c
employee_t person1;

strcpy(person1.first, "Jason");
strcpy(person1.last, "Smith");
person1.ID = 17;
person1.hourlypay = 9.50;
print(person1);
```

After the first four lines, the picture is as follows:

![](img/bbbd8c71a6bd5bba7787e429c04163d6_447_0.png)

When the print function gets called, we first set up space for the formal parameter worker. Next, we COPY all of the contents from person1 into worker. The resulting picture is as follows:

![](img/bbbd8c71a6bd5bba7787e429c04163d6_447_1.png)

The critical point here is that ALL the contents get copied. Changes made in worker (though print doesn't make any.) would NOT be reflected in the variable person1, when the function finished. This observation is true for all statically allocated memory within the struct. So far, all the variable declarations shown in this book have been statically allocated memory. (In the next chapter, you will be shown how to dynamically allocate memory using the malloc function.)

From this point on, when we print, we are accessing the components of worker, printing out the appropriate information, then finishing the function. When we do, all the memory for the function, including worker and all of its components, are wiped out and we return to main with the original picture.

### Pass by Reference

Although the programmer does no extra work here, it can be seen that this copying step could potentially be inefficient, especially if a structure is particularly large. Thus, it is often recommended that structs be passed by reference.

Here is the print function, rewritten using pass by reference:

```c
void print(employee_t* worker) {
    printf("%s: %s %s, hourly pay = $%.2lf\n", (*worker).ID,
           (*worker).first, (*worker).last,
           (*worker).hourlypay);
}
```

As previously discussed in the chapter with pass by reference, the variable worker is a pointer and *worker refers to the struct to which worker is pointing. Then, to access any component of that struct, the dot operator is used. Let's consider tracing through the following code that calls THIS print function:

```c
employee_t person1;
strcpy(person1.first, "Jason");
strcpy(person1.last, "Smith");
person1.ID = 17;
person1.hourlypay = 9.50;
print(&person1);
```

Clearly, the picture up until the function call is identical, since no code has been changed. The difference occurs in how the function call is set up. Since worker is now a pointer, it doesn't get memory for a whole struct. Instead, it will simply point to the memory address specified by the actual parameter, the memory address of person1, in main:

![](img/bbbd8c71a6bd5bba7787e429c04163d6_448_0.png)
