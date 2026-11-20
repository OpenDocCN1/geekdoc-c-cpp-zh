
## 13.2 Dynamic Representations

- SR 13.4 A dynamic data structure is constructed using references to link various objects together into a particular organization. It is dynamic in that it can grow and shrink as needed. New objects can be added to the structure, and obsolete objects can be removed from the structure at run time by adjusting references between objects in the structure.

- SR 13.5 To insert a node into a list, first find the node that comes before the new node (let’s call it beforeNode). Then, set the new node’s next pointer equal to beforeNode’s next pointer. Then, set beforeNode’s next pointer to the new node. A special case exists when inserting a node at the beginning of the list.

- SR 13.6 To delete a node from a list, first find the node that comes before the node to be deleted (let’s call it beforeNode). Then, set beforeNode’s next pointer to the deleted node’s next pointer. A special case exists when deleting the first node of the list.

```
set count = 0;
current = first;
while current != null
   count++;
   current = current.next;
return count;
```

- SR 13.8 Each node in a doubly linked list has references to both the node that comes before it in the list and the node that comes after it in the list. This organization allows for easy movement forward and backward in the list, and simplifies some operations.

- SR 13.9 A header node for a linked list is a special node that holds information about the list, such as references to the front and rear of the list and an integer to keep track of how many nodes are currently in the list.

## 13.3 Linear Data Structures

- SR 13.10 A queue is a linear data structure like a list, but it has more constraints on its use. A general list can be modified by inserting or deleting nodes anywhere in the list, but a queue only adds nodes to one end (enqueue) and takes them off of the other (dequeue). Thus, a queue uses a first-in, first-out (FIFO) approach.

- SR 13.11 The contents of the queue from front to rear are: 72 37 15

- SR 13.12 A stack is a linear data structure that adds (pushes) and removes (pops) nodes from one end. It manages information using a last-in, first-out (LIFO) approach.

- SR 13.13 The contents of the stack from top to bottom are: 37 72 5

- SR 13.14 The Stack class is defined in the java.util package of the Java standard class library. It implements a generic stack ADT. The Stack class stores Object references, so the stack can be used to store any kind of object.

## 13.4 Non-Linear Data Structures

- SR 13.15 Trees and graphs are both non-linear data structures, meaning that the data they store is not organized in a linear fashion. Trees create a hierarchy of nodes. The nodes in a graph are connected using general edges.

- SR 13.16 a. tree, b. graph, c. graph, d. tree

## 13.5 The Java Collections API

- SR 13.17 The Java Collections API is a set of classes in the Java standard class library that represents collections of various types, such as ArrayList and LinkedList.

- SR 13.18 A generic type is a collection object that is implemented such that the type of objects it manages can be established when the collection is created. This allows some compile-time control over the types of objects that are added to the collection and eliminates the need to cast the objects when they are removed from the collection. All collections in the Java Collections API have been implemented as generic types.

## Symbols

- -- (decrement operator), 80-81
- '' (single quotes for character literals), 73
- - (subtraction operator), 75
- != (equal to operator), 209-210
- " " (double quotes for character string literals), 29, 58, 63, 75
- $ (dollar sign character), 31-32
- % (remainder operator), 75, 277-278
- %= (remainder assignment operator), 81-82
- & (AND bitwise operator), 667
- && (AND logical operator), 210-212
- () (parentheses), 62-63, 77-78, 85-86, 115, 213
  - arithmetic expressions, 77-78
  - boolean expressions, 213
  - casting data conversion, 85-86
  - invoking methods, 115
  - operator precedence using, 62-63, 77-78
- * (asterisk for Import declaration), 125
- *= (multiplication assignment operator), 81
- * (multiplication operator), 75
- . (dot operator for accessing methods), 115
- / (division operator), 75-76
- / (slash for path separation), 244
- /* and */ (multiple line comments), 30
- /** and */ (external comments), 30
- // (comments), 28, 30
- /= (division assignment operator), 81

- ? : (conditional operator), 274-275
- [] (square brackets for arrays), 380-381, 384
- \' (single quote escape sequence), 63
- \" (double quote escape sequence), 63
- \\ (backslash escape sequence), 63
- \b (backspace escape sequence), 63
- \n (newline escape sequence), 63
- \r (carriage return escape sequence), 63
- \t (tab escape sequence), 63
- ^ (XOR bitwise operator), 667-678
- _ (underscore character), 31-32
- { } (class definition), 28-29
- {} (braces for if statements), 221, 225
- | (NOT logical operator), 210-212
- || (OR bitwise operator), 667-678
- || (OR logical operator), 210-212
- ~ (NOT bitwise operator), 667
- + (plus symbol), 60-62, 75
  - addition operator, 75
  - string concatenation, 60-62
- ++ (increment operator), 80-81
- += (addition assignment operator), 81
- < (less than relational operator), 209-210
- << (left-shift bitwise operator), 669
- <= (less than or equal to relational operator), 209-210
- <> (HTML tags), 98

- -= (subtraction assignment operator), 81
- == (not equal to operator), 209-210
- > (greater than relational operator), 209-210
- >= (greater than or equal to relational operator), 209-210
- >> (right-shift bitwise operator), 669
- >>> (right-shift with zeros bitwise operator), 669

### A

- Abstract classes, 461-462
- abstract data types (ADT), 618
- abstract methods, 323
- abstract modifier (reserved word), 323, 461-462, 673
- Abstract Windowing Toolkit (AWT), 144, 468-469
- accessor methods, encapsulation, 171-172
- action events, 195-196, 248-251, 257-259
- actual parameters (arguments), 175
- adapter classes, extended events using, 471-474
- add method, 145
- addresses, 13, 21, 23-24
  - Internet, 21, 23-24
  - memory, 13
  - network, 21
- Advanced Research Projects Agency (ARPA) network (ARPANET), 23
- aggregation, 316-320
- algorithms, 332-333
- aliases, 116-118
- analog signals, 4-5
- AND bitwise operator (&), 667
- applets, 95–103, 601–611, 681–682
  - appletviewer tool for, 95–96
  - applications compared to, 95–96
  - bytecode for, 96
  - drawing shapes, 99–103
  - executing, 96–98
  - fractals, 604–611
  - Graphics class, 99–103
  - HTML tags <> for, 98
  - import statements for, 96–97
  - Java programming, 95–103, 681–682
  - methods for, 97, 681–682
  - paint method, 97
  - public declaration of, 97
  - recursion used for, 601–611
  - tiled pictures, 601–604
  - World Wide Web execution of, 98
- application programming interfaces (API), 27, 122–123, 634–635
- applications, 4, 95–96
- arc angle, 101
- architecture, computer
  - hardware functions, 11–13
- arg identifier, 31, 402–403
- arguments, command-line, 402–403. See also parameters
- arithmetical unit, 17
- ArrayList class, 245–247
- arrays, 245–246, 272, 575–578
  - bounds checking, 384–389
  - characters in, 386–389
  - command-line arguments, 402–403
  - constructors and, 398–400, 405–407
  - declaration, 381–401
  - elements, 380–381
  - event-driven programs using, 418–432, 575–578
  - graphical user interfaces (GUIs), 413–432, 575–578
  - index (subscript) values, 245, 380–381, 384–389
  - initializer lists, 389–390
  - instantiation, 381–382, 392–394, 398–400
  - int [] declaration, 381–382, 408
  - integers in, 384–386
  - key events using, 427–432
  - lists as, 575–578
  - mouse events using, 418–426
  - multidimensional, 412–413
  - new operator, 381–382, 392–393
  - objects and, 381–384, 392–401
  - off-by-one errors, 384
  - parameters as, 390–391, 402–407
  - polygons drawn using, 413–417
  - polylines drawn using, 414–416
  - ragged, 413
  - square brackets [] used for, 380–381, 384
  - syntax, 389
  - two-dimensional, 408–412
  - variable-length parameter lists, 404–407
  - variables in, 381–384, 389–390
- ASCII character set, 73–74, 661–662
- assembly language, 37
- assignment, 67–69, 77–78, 81–82, 85
  - arithmetic operator and, 77–78
  - precedence operator, 81
  - data conversion, by, 85
  - data values and, 67–69
  - division by, 81
  - expressions and, 67, 77–78, 81–82
  - Java defined operations, 81–82
  - multiplication (*), 81
  - operators (≠), 67, 77–78, 81–82
  - remainder (%), 81–82
  - statements, 67–69
  - subtraction (–), 81
  - variables and, 67–69
- asterisk (*) for Import declaration, 125
- autoboxing, 143

### B

- background color, 101
- base case, 584–585
- base value, 7
- bevel borders, 367–368
- binary operators, 76
- binary search, 515–518
- binary trees, 631
- binary values, 7–10, 653
- bits, 9–10, 653
- black-box testing, 347–348
- block statements, 219–223
- boolean expressions, 208–213, 226–229
  - conditional statement decisions and, 208
  - data comparison using, 226–229
  - equality operators, 209–210
  - if statements, 208, 212–213, 226–229
  - logical operators, 210–212
  - loop execution time using, 209
  - parentheses () for, 213
  - relational operators, 209–210
  - short-circuited operations, 211–212
  - truth tables, 210–212
- boolean literals, 74
- boolean operators, 668
- boolean primitive data types, 74, 85, 141
- borders, 356–359, 365–369
  - bevel, 367–368
  - compound, 368
  - empty, 367–368
  - etched, 367–368
  - GUI programs for, 365–369
  - layouts matcher for, 356–359
  - line, 367–368
  - matte, 368–369
  - Swing components use of, 365–369
  - titled, 368
- boundaries, 347–348
  - black-box testing, 347–348
  - equivalence categories for, 347–348
- bounding rectangle, 99–101
- bounds checking, 384–389
  - array index (subscript) values, 384–389
  - characters, 386–389
