

| Line | Code window | Visibility region (Column 3) |
| :--- | :--- | :--- |
| 1 | //Visibility of an identifier | a and b are visible only |
| 2 | #include <stdio.h> | within function prototype |
| 3 | int func(int a, int b); | |
| 4 | int c; | |
| 5 | main() | |
| 6 | { | d is visible from this point till |
| 7 | int d; | the end of the function main |
| 8 | // Statements | |
| 9 | } | |
| 10 | int e; | e is visible from this |
| 11 | int func(int f, int g) | point till the end of the |
| 12 | { | file, including the |
| 13 | int h; | function func. It |
| 14 | // Statements | is not visible inside |
| 15 | label: | the function main |
| 16 | // Statements | |
| 17 | goto label; | f, g, h and label |
| 18 | } | are visible only |
| | | within the function func |

An identifier cannot be used outside the region in which it is visible. If it is used, it leads to a compilation error. The piece of code in Program 7-8 illustrates this fact.

| Line | Prog 7-8.c | Output window |
| :--- | :--- | :--- |
| 1 | //An identifier used outside its scope | Compilation error "Undefined symbol 'a' in function func" |
| 2 | #include <stdio.h> | Remarks: |
| 3 | void func(); | • The identifier a declared (actually defined) in line number 6 has a local scope and is visible only inside the function main |
| 4 | main() | • The usage of identifier a in the function func is not valid since it is not visible there |
| 5 | { | What to do: |
| 6 | int a=20; | • Either define a in the global scope so that it is visible in both the functions main and func or re-define identifier a in the function func |
| 7 | printf("The value of a in main is %d\n",a); | |
| 8 | func(); | |
| 9 | } | |
| 10 | void func() | |
| 11 | { | |
| 12 | printf("The value of a in func is %d\n",a); | |
| 13 | } | |

### 7.2.4.1 Shadowing and Name Resolution

When an identifier with a same name is defined in different scopes, all the definitions refer to separate objects. Now when the identifier is used in an expression, it should be determined as to which object this usage of identifier refers to. The principle of shadowing helps in determining the object to which a particular usage of an identifier refers to. Shadowing states that the definition of an identifier in the immediate scope (i.e. present or current scope) shadows (i.e. hides, supersedes) the definitions of the identifier present in the enclosing scope.

Name resolution is a process by which a name (i.e. an identifier) used in an expression is associated with a declaration. It uses the principle of shadowing and works as follows:

- 1. The declaration of a name is searched in the immediate scope. If the declaration is found, the name is resolved and is associated with the declaration.
- 2. If the declaration is not found, the enclosing scope is searched. If the declaration is found, the name is resolved and is associated with the declaration.
- 3. If the declaration is still not found, the process in Step 2 is repeated until either a declaration is found or the global scope has been searched.
- 4. If the global scope has been searched and no declaration has been found, the use of the identifier name is flagged as an error.

> In some places, the word declaration is used in place of definition. The places where declaration actually means definition can be determined by the context.

The piece of code in Program 7-9 illustrates the principle of shadowing and name resolution.

| Line | Prog 7-9.c | Output window |
| :--- | :--- | :--- |
| 1 | //Shadowing and name resolution | The value of a in line 6 is 10 |
| 2 | #include <stdio.h> | The value of a in line 10 is 20 |
| 3 | int a=10; // <-- identifier a defined in file/global scope | The value of a in line 14 is 30.500000 |
| 4 | main() | Remarks: |
| 5 | { | • To resolve the usage of the |
| 6 | printf("The value of a in line 6 is %d\n",a); | identifier a in line number 6, |
| 7 | } | the immediate scope is |
| 8 | int a=20; // <-- This definition of a shadows the definition | searched. Since there is no |
| 9 | | // of a present in the global scope | declaration of a in the |
| 10 | printf("The value of a in line 10 is %d\n",a); | immediate scope, the enclosing |
| 11 | { | scope, i.e. global scope is |
| 12 | float a=30.5; // <-- This definition of a shadows the definition of a | searched. The declaration of a |
| 13 | | // present in the global scope and the enclosing block scope | is found and the usage of a |
| 14 | printf("The value of a in line 14 is %f\n",a); | in line number 6 is associated |
| 15 | | | with this declaration (actually |
| 16 | } | definition). Hence, the value of |
| 17 | } | of a in line number 6 is 10 |
| | | • To resolve the usage of identifier a in line number 10, the immediate scope, i.e. block scope is searched. The declaration of a is found in line number 8 and the usage of a is resolved with this declaration. Hence the value of a in line number 10 is 20 |
| | | • Similarly, the usage of a in line number 14 is resolved with the declaration present in the immediate block scope at line number 12 |

## 7.3 Linkage

Linkage is a process by which the identifiers declared in different scopes, or in the same scope more than once, are made to refer to the same data object or the function. There are three different types of linkage:

- 1. External linkage
- 2. Internal linkage
- 3. No linkage

### 7.3.1 External linkage

The C language allows a program to be spread across two or more files, compiled separately and then linked together. In a program that consists of a set of translation units (i.e. files) and libraries; each declaration of a particular identifier with an external linkage denotes the same object or the function. An identifier with an external linkage can be used anywhere within a multi-file program.

The linkage of an identifier can be made external by using extern storage class specifier in the declaration statement. All the global variables and functions by default have external linkage.

The code snippet in Program 7-10 illustrates the use of identifiers with an external linkage.

| Line | Prog 7-10 one.c | two.c | Project window new10.prj |
| :--- | :--- | :--- | :--- |
| 1 | //External linkage | int a=20; | Files |
| 2 | #include <stdio.h> | fun() | • one.c |
| 3 | fun(); | { | • two.c |
| 4 | main() | printf("In fun value of a is %d", a); | |
| 5 | { | } | |
| 6 | extern int a; | | |
| 7 | printf("In main value of a is %d", a); | | |
| 8 | fun(); | | |
| 9 | } | | |
| | | | Output window<br>In main value of a is 20<br>In fun value of a is 20<br>Remarks:<br>• By default, all the global variables and the functions have external linkage<br>• Global variable a and the function fun defined in two.c have external linkage<br>• The linkage of the identifier a declared in line number 6 in one.c is made external by using extern storage class specifier<br>• The declaration of a in line number 6 and the use of function fun in line number 8 in the file one.c refers to the definitions in the file two.c<br>• Although a is defined in the file two.c, it is mandatory to declare the identifier a in the file one.c before its usage |

Figure 7.2 Illustrates the execution of the multi-file program using Turbo C 3.0.

![](img/3d14756609e8eafda95ec23c7624d706_437_0.png)

(a) Edit window

![](img/3d14756609e8eafda95ec23c7624d706_437_1.png)

(b) User screen

Figure 7.2 Snapshots of the multi-file program and its execution using Turbo C 3.0

The objects with an external linkage are accessible within all the translation units of a program and hence must be uniquely defined. Multiple definitions of an identifier with external linkage in different translation units lead to linker errors. The piece of code in Program 7-11 illustrates this fact.

| Line | Prog 7-11 one.c | two.c | Project window new11.prj |
| :--- | :--- | :--- | :--- |
| 1 | // Usage of objects with external linkage | int a=20; | Files |
| 2 | // in multiple translation units | fun() | • one.c |
| 3 | #include <stdio.h> | { | • two.c |
| 4 | fun(); | printf("The value of a in func is %d",a); | |
| 5 | main() | } | |

