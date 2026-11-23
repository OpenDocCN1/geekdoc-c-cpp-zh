
temp.all_cents = all_cents + amount2.all_cents;
return temp;
}
```

Notice the following line from this member operator definition:

```
temp.all_cents = all_cents + amount2.all_cents;
```

The first argument to + is an unqualified all_cents, and so it is the member variable all_cents of the calling object.

Overloading an operator as a member operator can seem strange at first, but it is easy to get used to the new details. Many experts advocate always overloading operators as member operators rather than as friends. That is more in the spirit of object-oriented programming. However, there is a big disadvantage to overloading a binary operator as a member operator. When you overload a binary operator as a member operator, the two arguments are no longer symmetric. One is a calling object and only the second "argument" is a true argument. This is unaesthetic, but it also has a very practical shortcoming. Any automatic type conversion will only apply to the second argument. So, for example, the following would be legal:

```
Money base_amount(100, 60), full_amount;
full_amount = base_amount + 25;
```

This is because Money has a constructor with one argument of type long, and so the value 25 will be considered a long value that is automatically converted to a value of type Money.

However, if you overload + as a member operator, then you cannot reverse the two arguments to +. The following is illegal:

```
full_amount = 25 + base_amount;
```

This is because 25 cannot be a calling object. Conversion of long values to type Money works for arguments but not for calling objects.

On the other hand, if you overload + as a friend, then the following is perfectly legal:

```
full_amount = 25 + base_amount;
```

## SYMBOLS

- ' ', single quotes for constant characters, 64
- !, Boolean not operator, 78, 112, 116
- !=, comparison not equal to operator, 77-78
- " ", double quotes for string characters, 63-64
- #, directive notation, 29
- %, remainder operator, 69-70
- &&, Boolean and operator, 77-78, 111-113
- &, ampersand symbol, 258-259, 264, 266-267, 497, 505-506
  - address-of operator, 497
  - call-by-reference parameters, 258-259, 264, 266-267, 505-506
  - memory locations and, 258-259
  - pointers, 497, 505-506
- ( ), parentheses, 70, 77-78, 83-85, 128, 180, 187, 193 arguments, 180
  - arithmetic order, 70
  - Boolean expressions, 77-78, 83-85
  - controlling expressions, 128
  - predefined functions and, 180, 187, 193
  - return statements, 193
  - type casting and, 187
- *, asterisk symbol, 22, 495-498, 938-939
  - dereferencing operator, 496-497, 938-939
  - multiplication operator, 22, 69
  - pointer variable declaration, 495-498
- --, decrement operators, 86-90, 141-142, 935, 941-943
- -=, subtraction operator, 69
- , comma for separation in declarations, 44, 422
- . dot operator, 44, 422
- . dot (calling) operator, 309, 529, 534
- /* and */, comment symbols, 92-93
- /, slash, 23
- //, division operator, 69-71
- /*, comment symbols, 92-93
- \0, null character, 443-444, 446
- \n, new line instruction, 23, 335-336, 341-342
- :, colon symbol, 541-542, 583-584
  - derived class separation, 583-584
  - inheritance and, 583-584
  - scope resolution operator, 541-542
- ;, semicolons, 24, 44, 129, 144, 147-148, 531
  - end of declarations, 24, 44, 129
  - for statements, 144, 147-148
  - structure definitions, 531
- [ ], square brackets, 374-375, 386-387, 417-418, 422, 478, 480
  - arrays using, 374-375, 386-387
  - multidimensional arrays and, 417-418, 422
  - variable declaration and, 374-375, 478
  - vectors using, 478, 480
- \", double quote escape sequence, 54
- \\, backslash escape sequence, 54
- \n, new-line instruction, 54-55, 58
- \a, alert escape sequence, 54
- \n, new-line instruction, 54
- \t, tab escape sequence, 54
- _ underscore symbol for identifiers, 69, 465-466
- {, braces, 24-25, 81, 83-85, 119-121, 136, 527, 531
  - C++ programming layout, 24-25
  - conditional statements and, 81
  - local variable declaration, 136
  - loop body execution, 83-85
  - nested statements and, 119-121, 136
  - structure member names, 527, 531
- || Boolean operator or, 77, 79, 111-113

- +, addition operator, 68-69
- +, string concatenation, 65-66
- ++, increment operators, 86-90, 139-142, 935, 941-943, 945
- <, predefined function header files, 180-182
- <, comparison less than operator, 77
- <<, >>, direction arrows, 21
- <<, insertion operator, 305, 312-314, 325, 453, 632-640
- <=, comparison less than or equal to operator, 77
- =, assignment operator, 68, 73, 80-81, 481, 497-498, 500, 553, 740, 836-837
  - arithmetic operators and, 68, 73
  - dynamic data structures and, 740
  - inheritance and, 836-837
  - objects used with, 553
  - pointers and, 497-498, 500, 740
  - variables and, 68, 497-498
  - vectors, 481
- ==, equal sign, 22, 446-447
- ==, comparison equal to operator, 77, 80-81, 446-447, 476
- ->, arrow operator, 724, 726
- >, comparison greater than operator, 77
- >=, comparison greater than or equal to operator, 77, 79
- >>, extraction operator, 305, 312-314, 453, 632-640
- n!, factorial function, 226-227
- <cstring> library, 448-449
- <string> library, 461, 463

## A

- abs function, 182-183
- Absolute value functions, 182-183
- Abstract data types (ADT), 571-580, 687-697
  - application file, 696
  - case study: DigitalTime-a Class Compiled Separately, 688-694
  - class types for, 571-580
  - compiling programs using, 687-697
  - implementation files, 575-580, 690-697
  - information hiding, 580
  - interface files, 575-576, 687-689
  - programming, 571-580
  - private member function changes, 576, 580, 687-688
  - separate compilation using, 687-697
  - reusable components of, 697
  - writing, rules for, 574-575
- Accessor functions, 551-552, 608
- Adapter container classes, 953-957
- addition (+), 68-69
- Addresses, 4-5, 32, 495-497, 514-515
  - address-of operator (&), 497
    - arithmetic performed on pointers, 514-515
    - memory location and, 4-5, 32
    - pointers, 495-497, 514-515
  - ADT, see Abstract data types (ADT)
- Algorithms, 12-16, 30-32, 208-209, 274, 394-396, 772-773, 791-792, 900-912, 965-978
  - abstraction, 900-912
  - array programs, 394-396
  - design, 208-209, 274, 394-396, 772-773
  - development of, 12-14
  - generic, 965-978
  - implementation phase, 15
  - logic errors, 30-31
  - object-oriented programming (OOP) for, 16-17
  - problem solutions using, 12-15
  - problem-solving phase, 15
  - procedural abstraction and, 208-209, 274
  - program design using, 15-16
  - programming use of, 12-16, 32
  - pseudocode, 209
  - recursion programs, 772-773, 791-792
  - templates for, 900-912, 965-978
- Ampersand symbol (&), 258-259, 264, 266-267, 497, 505
- Ancestor class, 820
- And operator (&&), 77-78, 111-113
- Appending to a file, 316-317
- Application file, ADT, 696
- Arguments, 179-180, 193-194, 196-197, 261-264, 328, 342-345, 383-403, 449-450, 532-533, 569-570, 729
  - array parameters for, 385-390
  - arrays and, 383-403, 449-450
  - C strings, 449-450
  - call-by-reference parameters, 261-264
  - call-by-value parameters, 193-194
  - character I/O, 342-345
  - const parameter modifier for, 388-391
  - constructors without, 569-570
  - default, 344-345
  - formal parameters and, 193-194, 196-197
  - function calls using, 179-180, 193-194, 261-264
  - function subtasks using, 261-264
  - functions in arrays, 383-403
  - incorrect order of, 196-197
  - indexed variables as, 383-385
  - linked lists as, 729
  - parentheses ( ) and, 180
  - predefined functions, 179-180, 449-450
  - programmer-defined functions, 193-194, 196-197
  - streams as, 328, 342-343
  - structures as, 532-533
- Arithmetic functions, 991
- Arithmetic operators, 68-73, 111-113, 514-515
  - addition (+), 68-69
  - assignment operator (=) and, 68, 73
  - Boolean operations compared to, 111-114
  - data types and, 68-71
  - division (/), 69-71
  - double used with, 69
  - expressions and, 68-71
  - int used with, 69-71
  - multiplication (*), 69
  - negative integers in, 70
  - op shorthand notation, 73
  - parentheses ( ) for order of, 70
  - pointer addresses using, 514-515
  - remainder (%), division with, 69-70
  - subtraction (-), 69
  - variables and, 68-71
- Array parameter, 385-390
- Array variables, 507-509
- Arrays, 373-439, 443-460, 507-513, 516-518, 642-664, 999-1000
  - arguments to functions, 383-403
  - base type, 375
  - C strings, 443-460
  - case study, Production Graph, 392-403
  - class members, 646-649
  - classes and, 642-664
  - const modifier, 376-378, 388-391
  - constructor calls for, 643
  - declaring, 374-380, 416-418, 443-444
  - dynamic, 507-513, 516-518, 649-664
  - errors in, 379-380
  - for loops used with, 376
  - functions and, 383-403
  - indexed variables and, 375-381, 383-385, 416, 422
  - index (subscript), 375, 379-380, 999-1000
  - int data types, 374-378
  - initializing, 381, 444-445
  - memory locations, 378-380, 387-388
  - multidimensional, 415-422, 516-518
  - overloading, 999-1000
  - parameters, 385-391, 408, 416-418
  - partially filled, 405-407
  - programming with, 405-414
  - referencing, 374-380
  - searching, 408-410
  - size of, 375-377, 388, 405-408, 416-418
  - sorting, 411-414
  - square brackets [ ] used for, 374-375, 386-387, 417-418
  - strings as types of, 443-460
  - subtasks for functions of, 393-395
  - two-dimensional, 417-422, 517-518
  - variables in, 374-381, 383-385, 443-450
- Arrow (->) operator, 724, 726
- Ask-before-iterating looping technique, 155, 157
- Assembly language, 8
- assert macro, 286-287
- Assignment operator (=), 68, 73, 80-81, 481, 497-498, 500, 553, 740, 836-837
- Assignment statements, 45-49, 497-498
  - pointers and, 497-498
  - variable values and, 45-49
- Associative containers, 957-964
- Asterisk symbol (*), 22, 69, 495-498
- atof function, 456
- atoi function, 456-457
- atol function, 456
- Augusta, Ada, 12-13
- Automatic variables, 504

## B

- Backslash, use, 23
- Base (stopping) cases, 778
- Base class, 812, 814-816, 824-826, 834
- Base type, 375
- Bidirectional iterators, 940-943
- Big-O notation, 968-970
- Binary digits, 4
- Binary tree, 742-743
- Bits (binary digits), 4, 32
- Black box analogy, 200-203.
  - See also Procedural abstraction
- Blocks, 133-136, 222-223
  - branching statements as, 135-136
  - functions and, 222-223
  - local variables and, 133-136, 222-223
  - nested, 135-136
  - scope, 135, 222-223
  - statement, 135
- bool values, 64, 114-116, 195
  - data type, 64
