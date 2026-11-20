
## Translation Unit

We know that during preprocessing our source code is expanded based on the preprocessor directives that we have used. This expanded source code is called a 'translation unit'. In professional development the program is split into several files, so preprocessor creates several translation units. Compiler compiles each translation unit into an object file. All these object files are then linked together by the linker to create a final executable file.

## Scope

Scope determines the portion of the program in which the variable or a function can be used. It is also known as availability or visibility. There are four possible scopes:

- (a) **Function prototype scope**: Function prototype scope is most restrictive and it ends at the end of prototype declaration of the function. This is the most restrictive as it ends at the end of prototype declaration of the function.
- (b) **Block scope**: Formal arguments of a function and the variables defined inside a function have block scope and they are available to statements within that function.
- (c) **Function scope**: The labels used with a **goto** statement have function scope. That is why **goto** cannot be used to take the control outside a function.
- (d) **File scope**: The variables defined outside all functions and the functions defined in a file have file scope. They are available to all statements in that translation unit.

## Linkage

We should be able to control whether variables and functions defined in one translation unit should be visible (be available) to the linker while processing other translation units. This is done by specifying the linkage of the variables and functions. C language supports 3 possible linkages:

- (a) **No linkage**: Linkage refers only to elements that have addresses at link/load time; thus, local variables defined inside a function have no linkage.
- (b) **Internal linkage**: Internal linkage can be specified using `static` keyword. If a variable or function in a translation unit has internal linkage, then it is only visible to the linker within that translation unit.
- (c) **External linkage**: The external linkage can be specified using the `extern` keyword. If a variable or function has external linkage, the linker can also see it when processing other translation units.

By default, following entities would have external linkage:

- (a) All functions
- (b) Variables that are defined outside all functions

## Storage Classes of Variables

Variables are stored in memory. Storage classes associated with them determine their ‘storage duration’ or ‘lifetime’. There are two possible lifetimes—static and automatic. Thus, strictly speaking there are only two storage classes—static and automatic. Variables that have static storage class exist throughout the execution of the program. Unlike this, variables that have automatic storage class are allocated new storage when control reaches the block in which they are defined and die when control goes out of the block. Since such variables come and go automatically when control reaches and exit from the block, they are called automatic variables.

C language provides 4 storage class specifiers—`auto`, `register`, `static`, `extern`. Of these, the last two can be used with functions too. When used with a variable they determine:

- (a) Where the variable would be stored
- (b) What will be its default initial value
- (c) What will be the scope (visibility) of the variable
- (d) What will be the life of the variable

We have already covered these properties in Chapter 11. But let me present them in a new light based on whether the variable is defined—as function parameter, or inside a function or outside all functions. We would also examine how a function behaves, when a storage class specifier is applied to it.

## Variable defined as a Function Parameter

- (a) Variable defined as a function parameter can either have no storage class specifier or register storage class specifier.
- (b) Its default value is the one received by it when the function is called.
- (c) It has no linkage, so it is available only to statements within the function.
- (d) It has automatic lifetime, so it dies when control returns from the function.

## Variable defined outside all Functions

- (a) Variable defined outside all functions cannot use auto or register storage class specifier. It can only use static, extern or no specifier.
- (b) Variable declared with extern storage class specifier is a declaration, so no storage is allocated for it in memory. (However, if we use extern int i = 5 ;, then it is a definition.) Variable defined with static or no storage class specifier is stored in memory.
- (c) Variable defined with extern storage is a declaration, so no question of its default initial value. Variable defined with static or no storage class specifier has a default initial value of 0.
- (d) Variable defined with extern storage class specifier or no specifier has external linkage, i.e., it is available in other translation units. Variable defined with static storage class specifier has internal linkage, i.e., it is visible only within that file (translation unit).
- (e) Variable defined with extern, static or no storage class specifier has static lifetime, i.e., it lives throughout the execution of the program.

## Variable defined inside a Function

- (a) Variable defined inside a function can use auto, register, static or extern storage class specifier.
- (b) Variable defined with auto, static or no storage class specifier is stored in memory. Variable defined with register storage class specifier is stored in CPU register if it is available. Variable with extern storage class specifier is merely a declaration and no storage is allocated for it.
- (c) Variable defined with auto, register or no storage class specifier has a garbage default initial value. Variable defined with static storage class specifier has a default value of 0.
- (d) Variable defined with auto, register or static storage class specifier has no linkage and hence is visible only within the function. Variable defined with extern storage class specifier has external linkage and hence is visible in other translation units.
- (e) Variable defined with the auto or register specifier have automatic lifetime. Variable defined with static or extern storage class specifier has static lifetime, i.e., it lives throughout the execution of the program.

## Storage Class Specifier for a Function

- (a) Storage class specifiers auto and register cannot be used with a function.
- (b) A function is stored in memory.
- (c) Unlike variables, a function does not have a default initial value.
- (d) A function defined with static storage class specifier has internal linkage, so it is visible within the translation unit in which it is defined. A function defined with extern storage class specifier or no specifier has external linkage, so it is visible to other translation units too.
- (e) A function defined with static, extern or no storage class specifier has static lifetime, i.e., it lives throughout the execution of the program.

## A Final Word

- (a) An extern declaration can be used to make a definition in another source file visible.
- (b) An extern declaration can be used to make a variable visible before its definition in the same source file.
- (c) An extern declaration is valid so long as the variable it refers to is defined once outside all functions in any translation unit.
- (d) Local variables and function arguments have no linkage. So, all variable definitions bind to different objects. For example, in the following function num has no linkage, hence the two num variables are bound to two different entities.

```cpp
int fun()
{
    int num = 10 ;
    {
        int num = 20 ;
    }
}
```

- (e) If we declare a variable to have internal linkage in a header file, each translation unit you include this file in will get its own copy of that variable.

## Passing 2-D Array to a Function

If we wish to pass 2-D arrays of different sizes to a function to get them displayed, it can be done as shown in the following program:

```cpp
#include <stdio.h>
void display ( int rows, int cols, int arr[ rows ][ cols ] ) ;
int main( )
{
    int arr1[ 3 ][ 5 ] = {
        1, 2, 3, 4, 5,
        6, 7, 8, 9, 10,
        11, 12, 13, 14, 15
    } ;
    int arr2[ 2 ][ 4 ] = {
        1, 2, 3, 4,
        6, 7, 8, 9
    } ;
    display ( 3, 5, arr1 ) ;
    display ( 2, 4, arr2 ) ;
    return 0 ;
}
void display ( int rows, int cols, int arr[ rows ][ cols ] )
{
    int i, j ;
    for ( i = 0 ; i < rows ; i++ )
    {
        for ( j = 0 ; j < cols ; j++ )
```
