
## CREDITS

| Role | Name |
|------|------|
| EXECUTIVE EDITOR | Robert Elliott |
| PROJECT EDITOR | John Sleeva |
| TECHNICAL EDITOR | Marc Gregoire |
| PRODUCTION EDITOR | Eric Charbonneau |
| COPY EDITOR | Sadie Kleinman |
| EDITORIAL DIRECTOR | Robyn B. Siesky |
| EDITORIAL MANAGER | Mary Beth Wakefield |
| MARKETING MANAGER | Ashley Zurcher |
| PRODUCTION MANAGER | Tim Tate |
| VICE PRESIDENT AND EXECUTIVE GROUP PUBLISHER | Richard Swadley |
| VICE PRESIDENT AND EXECUTIVE PUBLISHER | Barry Pruett |
| ASSOCIATE PUBLISHER | Jim Minatel |
| PROJECT COORDINATOR, COVER | Lynsey Stanford |
| PROOFREADERS | Maraya Cornell and Paul Sagan, Word One |
| INDEXER | Johna VanHoose Dinse |
| COVER DESIGNER | Michael E. Trent |
| COVER IMAGE | ©Istockphoto |

## ACKNOWLEDGMENTS

**THE AUTHOR IS ONLY ONE MEMBER** of the large team of people necessary to get a book into print. I'd like to thank the John Wiley & Sons and Wrox Press editorial and production teams for their help and support throughout.

I would particularly like to thank my technical editor, Marc Gregoire, for doing such an outstanding job of reviewing the text and checking out all the code fragments and examples in the book. His many constructive comments and suggestions for better ways of presenting the material has undoubtedly made the book a much better tutorial.

As always, the love and support of my wife, Eve, has been fundamental to making it possible for me to write this book alongside my other activities. She provides for my every need and remains patient and cheerful in spite of the effect that my self-imposed workload has on family life.

## CONTENTS

### INTRODUCTION xxxiii

## CHAPTER 1: PROGRAMMING WITH VISUAL C++ 2010 1

### The .NET Framework 2
### The Common Language Runtime 2
### Writing C++ Applications 3
### Learning Windows Programming 5
### Learning C++ 5
### The C++ Standards 5
### Attributes 6
### Console Applications 6
### Windows Programming Concepts 7
### What Is the Integrated Development Environment? 9
### The Editor 9
### The Compiler 10
### The Linker 10
### The Libraries 10
### Using the IDE 10
### Toolbar Options 12
### Dockable Toolbars 12
### Documentation 13
### Projects and Solutions 13
### Setting Options in Visual C++ 2010 27
### Creating and Executing Windows Applications 28
### Creating a Windows Forms Application 31
### Summary 32

## CHAPTER 2: DATA, VARIABLES, AND CALCULATIONS 35

### The Structure of a C++ Program 36
### The main() Function 44
### Program Statements 44
### Whitespace 46
### Statement Blocks 47
### Automatically Generated Console Programs 47

### Defining Variables 49
- Naming Variables 49
- Declaring Variables 50
- Initial Values for Variables 51

### Fundamental Data Types 52
- Integer Variables 52
- Character Data Types 53
- Integer Type Modifiers 55
- The Boolean Type 56
- Floating-Point Types 56
- Literals 58
- Defining Synonyms for Data Types 59
- Variables with Specific Sets of Values 59

### Basic Input/Output Operations 61
- Input from the Keyboard 61
- Output to the Command Line 62
- Formatting the Output 63
- Escape Sequences 64

### Calculating in C++ 66
- The Assignment Statement 66
- Arithmetic Operations 67
- Calculating a Remainder 72
- Modifying a Variable 73
- The Increment and Decrement Operators 74
- The Sequence of Calculation 76

### Type Conversion and Casting 78
- Type Conversion in Assignments 79
- Explicit Type Conversion 79
- Old-Style Casts 80

### The Auto Keyword 81

### Discovering Types 81

### The Bitwise Operators 82
- The Bitwise AND 82
- The Bitwise OR 84
- The Bitwise Exclusive OR 85
- The Bitwise NOT 86
- The Bitwise Shift Operators 86

### Introducing Lvalues and Rvalues 88

### Understanding Storage Duration and Scope 89
- Automatic Variables 89
- Positioning Variable Declarations 92
- Global Variables ... 92
- Static Variables ... 96
- Namespaces ... 96
- Declaring a Namespace ... 97
- Multiple Namespaces ... 99
- C++/CLI Programming ... 100
- C++/CLI Specific: Fundamental Data Types ... 101
- C++/CLI Output to the Command Line ... 105
- C++/CLI Specific — Formatting the Output ... 106
- C++/CLI Input from the Keyboard ... 109
- Using safe_cast ... 110
- C++/CLI Enumerations ... 111
- Discovering C++/CLI Types ... 116
- Summary ... 116

## CHAPTER 3: DECISIONS AND LOOPS ... 121
- Comparing Values ... 121
- The if Statement ... 123
- Nested if Statements ... 124
- Nested if-else Statements ... 128
- Logical Operators and Expressions ... 130
- The Conditional Operator ... 133
- The switch Statement ... 135
- Unconditional Branching ... 139
- Repeating a Block of Statements ... 139
- What Is a Loop? ... 139
- Variations on the for Loop ... 142
- The while Loop ... 150
- The do-while Loop ... 152
- Nested Loops ... 154
- C++/CLI Programming ... 157
- The for each Loop ... 161
- Summary ... 163

## CHAPTER 4: ARRAYS, STRINGS, AND POINTERS ... 167
- Handling Multiple Data Values of the Same Type ... 168
- Arrays ... 168
- Declaring Arrays ... 169
- Initializing Arrays ... 172
- Character Arrays and String Handling ... 174
- Multidimensional Arrays ... 177

### Indirect Data Access 180
- What Is a Pointer? 181
- Declaring Pointers 181
- Using Pointers 182
- Initializing Pointers 183
- The sizeof Operator 190
- Constant Pointers and Pointers to Constants 192
- Pointers and Arrays 194

### Dynamic Memory Allocation 201
- The Free Store, Alias the Heap 201
- The new and delete Operators 202
- Allocating Memory Dynamically for Arrays 203
- Dynamic Allocation of Multidimensional Arrays 206

### Using References 206
- What Is a Reference? 207
- Declaring and Initializing Lvalue References 207
- Defining and Initializing Rvalue References 208

### Native C++ Library Functions for Strings 208
- Finding the Length of a Null-Terminated String 209
- Joining Null-Terminated Strings 210
- Copying Null-Terminated Strings 211
- Comparing Null-Terminated Strings 212
- Searching Null-Terminated Strings 213

### C++/CLI Programming 215
- Tracking Handles 216
- CLR Arrays 217
- Strings 233
- Tracking References 244
- Interior Pointers 244
- Summary 247

## CHAPTER 5: INTRODUCING STRUCTURE INTO YOUR PROGRAMS 251

### Understanding Functions 252
- Why Do You Need Functions? 253
- Structure of a Function 253
- Using a Function 256

### Passing Arguments to a Function 259
- The Pass-by-value Mechanism 260
- Pointers as Arguments to a Function 262
- Passing Arrays to a Function 263
- References as Arguments to a Function 267
- Use of the const Modifier 270
- Rvalue Reference Parameters 271
- Arguments to main() 273
- Accepting a Variable Number of Function Arguments 275

### Returning Values from a Function 277
- Returning a Pointer 277
- Returning a Reference 280
- Static Variables in a Function 283

### Recursive Function Calls 285
- Using Recursion 288

### C++/CLI Programming 289
- Functions Accepting a Variable Number of Arguments 289
- Arguments to main() 290
- Summary 292

## CHAPTER 6: MORE ABOUT PROGRAM STRUCTURE 295

### Pointers to Functions 295
- Declaring Pointers to Functions 296
- A Pointer to a Function as an Argument 299
- Arrays of Pointers to Functions 301

### Initializing Function Parameters 302

### Exceptions 303
- Throwing Exceptions 305
- Catching Exceptions 306
- Exception Handling in the MFC 307

### Handling Memory Allocation Errors 308

### Function Overloading 310
- What Is Function Overloading? 310
- Reference Types and Overload Selection 313
- When to Overload Functions 313

### Function Templates 314
- Using a Function Template 314

### Using the decltype Operator 317

### An Example Using Functions 318
- Implementing a Calculator 319
- Eliminating Blanks from a String 322
- Evaluating an Expression 322
- Getting the Value of a Term 325
- Analyzing a Number 326
- Putting the Program Together 330
- Extending the Program 331
