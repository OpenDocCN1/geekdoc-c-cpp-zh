
```
main[1] print year
year = 1
main[1] print amount
amount = 1050.0
main[1]
```

### Fig. E.25 | Printing year and amount during the first iteration of Interest's for.

tion, the debugger notifies you that the breakpoint at line 18 has been reached a second time. The debugger pauses each time a line where a breakpoint has been set is about to execute—when the breakpoint appears in a loop, the debugger pauses during each iteration. Print the values of variables year and amount again to see how the values have changed since the first iteration of the for (Fig. E.26).

```
main[1] cont
> 1
1,050.00
Breakpoint hit: "thread-main", Interest.main(), line=18 bci=54
18 System.out.printf("%4d%,20.2f%n", year, amount);
main[1] print amount
amount = 1102.5
main[1] print year
year = 2
main[1]
```

### Fig. E.26 | Printing year and amount during the second iteration of Interest's for.

- 7. Removing a breakpoint. You can display a list of currently set breakpoints by typing clear (Fig. E.27). Suppose you're satisfied that the Interest application's for statement is working properly, so you want to remove the breakpoint at line 18 (Fig. 5.6) and allow the remaining iterations of the loop to proceed normally. You can remove the breakpoint at line 18 by typing clear Interest:18. Now type clear to list the remaining breakpoints in the application. The debugger should indicate that only the breakpoint at line 10 remains (Fig. E.27). This breakpoint has already been reached and thus will no longer affect execution.

```
main[1] clear
Breakpoints set:
breakpoint Interest:10
breakpoint Interest:18
main[1] clear Interest:18
Removed: breakpoint Interest:18
main[1] clear
Breakpoints set:
breakpoint Interest:10
main[1]
```

### Fig. E.27 | Removing the breakpoint at line 18.

- 8. Continuing execution after removing a breakpoint. Type cont to continue execution. Recall that execution last paused before the printf statement in line 18 (Fig. 5.6). If the breakpoint at line 18 was removed successfully, continuing the application will produce the correct output for the current and remaining iterations of the for statement without the application halting (Fig. E.28).

```
main[1] cont
> 2
3 1,102.50
4 1,157.63
5 1,215.51
6 1,276.28
7 1,340.10
8 1,407.10
9 1,477.46
10 1,551.33
1,628.89
The application exited
C:\examples\app>
```

### Fig. E.28 | Application executes without a breakpoint set at line 22.

## E.7 Wrap-Up

In this appendix, you learned how to insert and remove breakpoints in the debugger. Breakpoints allow you to pause application execution so you can examine variable values with the debugger’s print command. This capability will help you locate and fix logic errors in your applications. You saw how to use the print command to examine the value of an expression and how to use the set command to change the value of a variable. You also learned debugger commands (including the step, step up and next commands) that can be used to determine whether a method is executing correctly. You learned how to use the watch command to keep track of a field throughout the life of an application. Finally, you learned how to use the clear command to list all the breakpoints set for an application or remove individual breakpoints to continue execution without breakpoints.

## Appendices on the Web

The following appendices are available at Java How to Program, 11/e's Companion Website (www.pearsonglobaleditions.com/deitel) as PDF documents:

- * Appendix F, Using the Java API Documentation
- * Appendix G, Creating Documentation with javadoc
- * Appendix H, Unicode®
- * Appendix I, Formatted Output
- * Appendix J, Number Systems
- * Appendix K, Bit Manipulation
- * Appendix L, Labeled break and continue Statements
- * Appendix M, UML 2: Additional Diagram Types
- * Appendix N, Design Patterns

These files can be viewed in Adobe® Reader® (get.adobe.com/reader).

This page intentionally left blank.

## Index

[Note: Page references for defining occurrences of terms appear in bold maroon.]

- Symbols
- -- predecrement/postdecrement 186
- - subtraction 103, 104
- \ subtraction 103, 104
- ^ boolean logical exclusive OR 259, 242
- _ truth table 242
- _SQL_wildcard character 1111, 1112
- . (dot) formatting flag 226
- ! logical NOT 239, 242
- = truth table 243
- != nor equals 106
- ? (wildcard type argument) 891
- ?: ternary conditional operator 165, 188
- . dot separator 127
- { left brace 91
- } right brace 91
- @FunctionInterface annotation 794
- @override annotation 433
- * multiplication 103, 104
- * SQL wildcard character 1110
- * wildcard in a file name 128
- *= multiplication assignment operator 186
- / division 103, 104
- / forward slash in end tags 959
- / ]Shell command 1169, 1195
- /* */ traditional comment 89
- /** */ Javadoc documentation comment 89
- // end-of-line comment 89
- /= division assignment operator 186
- /classpath ]Shell command 1196
- /drop ]Shell command 1196, 1198
- /edit ]Shell command 1173, 1195, 1197
- /env ->class-path ]Shell command 1191
- /exit ]Shell command 1175, 1196
- /help ]Shell command 1196
- /history ]Shell command 1167, 1196
- /iid ]Shell command 1169, 1195
- /imports ]Shell command 1191, 1196
- /1st ]Shell command 1168, 1195
- /methods ]Shell command 1189, 1196
- /open ]Shell command 1180, 1196
- /reload ]Shell command 1169, 1196, 1197
- /reset ]Shell command 1171, 1196
- /save ]Shell command 1180, 1196
- /set editor command in ]Shell command 1193
- /set feedback ]Shell command 1198
- /set ]Shell command 1196, 1200
- /set start ]Shell command 1191, 1196, 1200
- /types ]Shell command 1177, 1178, 1196
- /vars ]Shell command 1196
- \ backslash escape sequence 96
- \ double-quote escape sequence 96
- \n newline escape sequence 95, 96
- \r carriage-return escape sequence 96
- \t horizontal tab escape sequence 96
- & boolean logical AND 239, 241
- && conditional AND 239, 241
- truth table 240
- % remainder 103, 104
- % SQL wildcard character 1111
- %= remainder assignment operator 186
- %b format specifier 243
- %c format specifier 118
- %d format specifier 100
- %f format specifier 117, 138
- % format specifier 97
- + addition 103, 104
- - (minus sign) formatting flag 225
- ++ preincrement/postincrement 186
- += addition assignment operator 185
- += string concatenation assignment operator 632
- < less than 106
- <![...]]> XML comment tags 959
- <= less than or equal 106
- <> angle brackets for XML elements 959
- <> diamond notation for generic type inference 711
- -= subtraction assignment operator 186
- == is equal to 106
- == to determine whether two references refer to the same object 451
- -> (arrow token in a lambda) 754
- > greater than 106
- >= greater than or equal to 106
- | boolean logical inclusive OR 239, 241
- || conditional OR 239, 240
- || truth table 241

### Numbers

- 0 format flag 319, 384
- 15 Puzzle exercise 1011

### A

- abbreviating assignment expressions 185
- abs method of Math 268
- absolute method of ResultSet 1131
- absolute path 667, 670
- absolute positioning 577
- absolute value 268
- abstract class 461, 465, 466, 467
- abstract implementation 736
- abstract keyword 466
- abstract method 466, 468, 470, 1222
- abstract superclass 466
- Abstract Window Toolkit (AWT) 541
- Abstract Window Toolkit Event package 276
- AbstractCollection class 736
- AbstractList class 736
- AbstractMap class 736
- AbstractQueue class 736
- AbstractSequentialList 736
- AbstractSet class 736
- AbstractTableModel class 1125, 1131
- fireTableStructureChanged method 1131
- access modifier 57
- access modifier 122, 123
- private 123, 387, 429
- protected 387, 429
- public 122, 387, 429
- access modifier in the UML - (private) 129
- access shared data 1041
- accessibility 603
- accessibility heuristic 370
- accessor method 396
- Accounts Payable System Modification exercise 505
- accounts receivable file 702
- accumulator register 375, 377
- acquire a lock 1026, 1026
- action 162, 169
- action expression in the UML 159
- action state in the UML 159, 247
- action state symbol 159
- action to execute 157
- ActionListener class (JavaFX) 562, 564
- activation record 274
- activity diagram 159, 162, 222, 247
- do...while statement 228
- for statement 222
- if statement 161
- if...else statement 162
- in the UML 169
- sequence statement 159
- switch statement 233
- while statement 169
- activity in the UML 159
- actual type arguments 877
- Ada Lovelace 68
- Ada programming language 68
- add method ArrayList<> 356 BigDecimal 412 BigInteger 816 LinkedList<> 715 List<> 710, 713
- add packages to JShell's CLASSPATH 1191
- add rows or columns to a GridPane 555
- addAll method Collections 716, 725 List 713
- addFirst method of LinkedList 715
- addition 58, 103
- addition compound assignment operator += 185
- addLast method of LinkedList 715
- addListener method of interface ObservableValue 566
- addTableModelListener method of TableModel 1125
- "administrative" section of the computer 58
- Agile Alliance (www.agilealliance.org) 81
- Agile Manifesto (www.agilemanifesto.org) 81
- agile software development 81, Airline Reservation System 367
- Alert class 1137
- AlertType.ERROR 1137
- alphabetic notation 103
- algorithm 157, 170, 177, 817
- binary search 849
- bubble sort 870
- bucket sort 870
- in Java Collections Framework 716
- insertion sort 857
- linear search 845
- merge sort 861
- quicksort 871
- selection sort 854
- alignment in a VBox (JavaFX) 144, 546
- Alignment property of a VBox (JavaFX) 144, 145, 546
- alpha software 83
- alphabetizing 621
- ALU (arithmetic and logic unit) 58
- AmbientLight class 997, 1009
- Analog Clock App exercise 1010
- Analytical Engine 68
- AnchorPane class (JavaFX) 577, 961
- AND (in SQL) 1117
- and method of functional interface IntPredicate 781
