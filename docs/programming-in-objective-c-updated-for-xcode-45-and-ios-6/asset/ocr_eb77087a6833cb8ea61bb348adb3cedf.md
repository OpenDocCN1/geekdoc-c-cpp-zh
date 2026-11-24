# Predefined Identifiers

Table B.2 lists identifiers that have special meanings in Objective-C programs.

| Identifier | Meaning |
| :--- | :--- |
| _cmd | A local variable automatically defined in a method that contains the selector for the method |
| __func__ | A local character string variable automatically defined in a function or method containing the name of the function or method |
| BOOL | Boolean value, typically used with YES and NO |
| Class | Class object type |
| id | Generic object type |
| IMP | Pointer to a method returning the value of type id |
| nil | Null object |
| Nil | Null class object |
| NO | Defined as (BOOL) 0 |
| NSObject | Root Foundation object defined in <Foundation/NSObject.h> |
| Protocol | Name of class for storing information about protocols |
| SEL | A compiled selector |
| self | A local variable automatically defined in a method that references the receiver of the message |
| super | The parent of the receiver of the message |
| YES | Defined as (BOOL) 1 |

# Comments

There are two ways to insert comments into program.A comment can begin with the two characters //, in which case any characters that follow on the line are ignored by the compiler.

A comment can also begin with the two characters /* and end when the characters */ are encountered. Any characters can be included inside the comment, which can extend over multiple lines of the program. A comment can be used anywhere in the program where a blank space is allowed. Comments, however, cannot be nested, which means that the first /* characters encountered end the comment, no matter how many /* characters you use.