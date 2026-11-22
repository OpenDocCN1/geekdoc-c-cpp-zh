# The Boolean Datatype

Boolean type variables are the variables that are declared as boolean type and have either a true or false value. You can declare a boolean type variable by using the bool keyword. The true or false values are stored as integers 0 and 1, respectively. Listing 4 shows how to declare a boolean type variable (you can find the BooleanEx.cpp file on the CD in the code/chapter 2 folder):

# Listing 4: Using the bool Keyword

```
#include <iostream.h>
int main()
{
    bool a = true;
    cout << "The value of the a boolean type variable is: "<<a;
    return 0;
}
```

# Output:

The value of the a boolean type variable is:1

> The bool datatype is compiler specific. Therefore, it may happen when you compile the code given in Listing 4, the compiler generates error.

In Listing 4, a boolean type variable is declared and the true value has been assigned to it. Moreover, the boolean type value of the variable is displayed. Now, let's discuss the void datatype.

# The void Datatype

The void datatype is a datatype that does not return any value. For example, a void datatype used with a function specifies that the function does not return any value. It is also used with functions to represent an empty argument list. The following code snippet shows the use of the void datatype:

```
void add(void);
```

In the preceding code snippet, the add function has a void parameter, which means that any parameter is not passed to it..

When the void datatype is used with a pointer, the pointer can point to any variable that is not declared with the const or volatile keyword. A void pointer can be converted into another type of data pointer by casting the void pointer into another type to dereference a void pointer, as shown in the following code snippet:

```
void *a;
int *x;
x=a; // not valid in c++, needs to cast
x=(int *)a;
```

In the preceding code snippet, the void pointer a is dereferenced by type casting it into the int datatype.