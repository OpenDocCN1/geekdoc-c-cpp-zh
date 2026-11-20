We can, but macros have a serious limitation—they have a global scope, whereas, scope of enum can either be global (if declared outside all functions) or local (if declared inside a function).

# Renaming Data Types with typedef

There is one more technique, which, in some situations, can help to clarify the source code of a C program. This technique is to make use of the **typedef** declaration. Its purpose is to redefine the name of an existing variable type.

For example, consider the following statement in which the type **unsigned long int** is given a new name **UTI**:

```
typedef unsigned long int UTI ;
```

Now we can declare variables of the type **unsigned long int** by writing,

```
UTI var1, var2 ;
```

instead of

```
unsigned long int var1, var2 ;
```

Thus, **typedef** provides a nice shortcut. Usually, uppercase letters are used for the new name to make it clear that we are dealing with a renamed data type.

While the increase in readability is probably not great in this example, it can be significant when the name of a particular data type is long and unwieldy, as it often is with structure declarations. For example, consider the following structure declaration:

```
struct employee
{
   char name[30] ; int age ; float bs ;
} ;
struct employee e ;
```

This structure declaration can be made handier to use when renamed using **typedef** as shown below.

```
struct employee
{
   char name[30] ; int age ; float bs ;
```