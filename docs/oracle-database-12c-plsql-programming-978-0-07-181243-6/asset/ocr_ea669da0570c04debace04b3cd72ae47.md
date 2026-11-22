# # Variables and Data Types

PL/SQL is a blocked programming language. Program units can be named or unnamed blocks. Unnamed blocks are known as anonymous blocks and are so labeled throughout the book. Named blocks are functions, procedures, and packages with internal functions and procedures, and objects types that include functions and procedures. As Chapter 11 explains, you can have static or instance functions and procedures, and specialized constructor functions that let you create instances of object types.

The PL/SQL coding style differs from that of the C, C++, and Java programming languages. For example, curly braces do not delimit blocks in PL/SQL. The DECLARE keyword starts the declaration section in anonymous block programs, and the function or procedure header, specification, or signature (name, parameter list, and return type) starts the declaration section in named block programs. The BEGIN keyword starts the execution block and ends the declaration block. The EXCEPTION keyword starts the exception block. The exception block ends with the END keyword, which also ends the program unit. While anonymous block programs are effective in some situations, the more common practice is to develop reusable subroutines—functions, procedures, packages, and object types.

You would typically use anonymous blocks when building scripts to seed data or perform one-time processing activities. Script files are text files that have SQL statements and/or PL/SQL anonymous blocks that perform a set of sequenced steps.

Anonymous blocks are also effective when you want to nest activity in another PL/SQL block's execution section. The basic anonymous block structure must contain an execution section. You can also put optional declaration and exception sections in anonymous blocks. Figure 4-1 illustrates both anonymous block (left) and named block (right) prototypes.

The declaration block lets you declare data types, structures, variables, and named functions and procedures. Declaring a variable means that you give it a name and a data type. You can also define a variable by giving it a name, a data type, and a value. You both declare and assign a value when defining a variable. While you can implement a named block in another program's declaration section, you can't implement named blocks anywhere else in a PL/SQL program. Likewise, anonymous blocks can only be implemented in another program's execution and exception sections. Chapter 3 provides examples of variable scope inside various anonymous and named blocks.

The following two subsections qualify the available PL/SQL data types and their basic use.

![](bbox=[0.31, 0.69, 0.68, 0.9])

FIGURE 4-1. PL/SQL block structure