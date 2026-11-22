
within the specified range can be represented. Different computers use a variety of representation schemes for type double. However, we can generally use the data type double and its associated operators (+, -, *, /, =, ==, <, and so on) without being concerned with these details of its implementation. Another example of data abstraction is the definition of a data type and associated operators for complex numbers given in Chapter 10.

## Information Hiding

One advantage of procedural abstraction and data abstraction is that they enable the designer to make implementation decisions in a piecemeal fashion. The designer can postpone making decisions regarding the actual internal representation of the data objects and the implementation of its operators. At the top levels of the design, the designer focuses on how to use a data object and its operators; at the lower levels of design, the designer works out the implementation details. In this way, the designer can hierarchically break down a large problem, controlling and reducing its overall complexity.

information hiding protecting the implementation details of a lower-level module from direct access by a higher-level module

If the details of a data object's implementation are not known when a higher-level module is implemented, the higher-level module can access the data object only through its operators. This limitation is actually an advantage: It allows the designer to change his or her mind at a later date and possibly to choose a more efficient method of internal representation or implementation. If the higher-level modules reference a data object only through its operators, a change in the data object's representation will require no change in a higher-level module. The process of protecting the implementation details of a lower-level module from direct access by a higher-level module is called information hiding.

## Reusable Code

encapsulate packaging as a unit a data object and its operators

One of the keys to productivity in software development is the writing of reusable code, code that can be reused in many different applications, preferably without having to be modified or recompiled. One way to facilitate reuse in C is to encapsulate a data object together with its operators in a personal library. Then we can use the #include preprocessor directive to give functions in a file access to this library.

Encapsulation is a powerful concept in everyday life that can be applied very profitably to software design. For example, one encapsulated object that we are all familiar with is an aspirin. Our familiarity is based strictly on what the object does (relieves pain and reduces fever) when activated through the standard interface (swallowing). Only its producers and prescribers care how an aspirin does what it does (the effect of acetylsalicylic acid on inflammation and blood flow to the skin surface). By applying the principles of procedural and data abstraction, we can package the "bitter" details of a complex problem's solution in equally neat, easy-to-use capsules.

## EXERCISES FOR SECTION 12.1

### Self-Check

- 1. Describe how each of the following encapsulated objects allows the user to focus on *what* the object does with little or no concern for *how* it does it:
- microwave oven
- television set
- calculator

## 12.2 Personal Libraries: Header Files

We have seen how the availability of C's standard libraries simplifies program development. However, the standard libraries are not extensive enough to handle every programming need. Often we write a function that would be useful in a context other than the one for which it was originally written. Copying the code of functions into other programs to allow reuse is possible but cumbersome, especially when compared to the way we get access to standard libraries. In fact, one can use the C preprocessor directive #include to make available personal libraries as well. Since C permits source code files to be compiled separately and then linked prior to loading and execution, we can provide our personal libraries as object files; programs using our personal libraries need not first compile the functions in them. If we take another look at a diagram first presented in Chapter 1 and now repeated in Fig. 12.1, we are in a better position to understand the rectangle and arrow that are in color. Until now, the "other object files" that have been linked to our code have been the standard C libraries. When we learn to make our own library files, these files can also be provided to the linker as part of preparing our program for execution.

### Header Files

header file text file containing the interface information about a library needed by a compiler to translate a program to machine code that uses the library or by a person to understand and use the library

To create a personal library, we must first make a header file—a text file containing all the information about a library needed by the compiler when compiling a program that uses the facilities defined in the library. Precisely this type of data is found in system header files such as stdio.h, math.h, and string.h. The form we recommend for a header file also provides all the information that a user of the library needs. Typical contents of a header file include:

- 1. a block comment summarizing the library's purpose
- 2. #define directives naming constant macros
- 3. type definitions
- 4. block comments stating the purpose of each library function and declarations of the form

```
extern prototype
```

### FIGURE 12.1 Preparing a Program for Execution

| Component | Description |
|-----------|-------------|
| Word Processor (editor) | Used to type in program and corrections |
| Source File Format | text |
| Compiler | Attempts to translate program into machine code |
| Error Messages | |
| Object File Format | binary |
| Other Object Files Format | binary |
| Linker | Resolves cross-references among object files |
| Executable File (load module) Format | binary |
| Loader | Copies executable file into memory; initiates execution of instructions |
| Input data | |
| Results | |

![](img/944e01ebbdc28f505e9d5f582696b394_690_0.png)

The use of the keyword extern in a function declaration notifies the compiler that the function's definition will be provided to the linker. Figure 12.2 shows a header file for our planet data type and operators from Chapter 10. In Fig. 12.3, we see the beginning of the source file that has need of facilities from this library. We are assuming here that the header file is named planet.h, and that it is located in the directory in which the preprocessor first looks for files whose names appear in quotation marks after a #include. This is system dependent, but, in many cases, the directory first searched would be the one in which the current source file resides.

### FIGURE 12.2 Header File planet.h for Personal Library with Data Type and Associated Functions

```
/* planet.h
*
* abstract data type planet
*
* Type planet_t has these components:
* name, diameter, moons, orbit_time, rotation_time
*
* Operators:
* print_planet, planet_equal, scan_planet
*/

#define PLANET_STRSIZ 10

typedef struct { /* planet structure */
char name[PLANET_STRSIZ]; /* equatorial diameter in km */
double diameter; /* equatorial diameter in km */
int moons; /* number of moons */
double orbit_time; /* years to orbit sun once */
double rotation_time; /* hours to complete one revolution on
axis */
} planet_t;

/*
* Displays with labels all components of a planet_t structure
*
extern void
print_planet(planet_t pl); /* input - one planet structure */
```

### FIGURE 12.2 (continued)

```
/*
 * Determines whether or not the components of planet_1 and planet_2
 * match
 */
extern int
planet_equal(planet_t planet_1, /* input - planets to
planet_t planet_2); /* compare */
/*
 * Fills a type planet_t structure with input data. Integer returned as
 * function result is success/failure/EOF indicator.
 * 1 => successful input of planet
 * 0 => error encountered
 * EOF => insufficient data before end of file
 *
 * In case of error or EOF, value of type planet_t output argument is
 * undefined.
 */
extern int
scan_planet(planet_t *plnp); /* output - address of planet_t structure to fill */
```

In our programming so far, we have used angular brackets (<>), as in
#include <stdio.h>
to indicate to the preprocessor that a header file is to be found in a system directory.
Quotes around the header file name, as in
#include "planet.h"
mark it as information about a library belonging to the programmer.

### FIGURE 12.3 Portion of Program That Uses Functions from a Personal Library

```
/*
 * Beginning of source file in which a personal library and system I/O library
 * are used.
 */
#include <stdio.h> /* system's standard I/O functions */
#include "planet.h" /* personal library with planet_t data type and
operators */
. . .
