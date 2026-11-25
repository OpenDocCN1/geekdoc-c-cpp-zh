```
case 0:
    std::cout << "s\n";
    break;
case 1:
    std::cout << " \n";
    break;
default:
    std::cout << "s\n";
}
```

The switch expression is the variable zombies. The two case sections catch different values of zombies. If the value is 0, the letter s makes the display text "You have killed 0 zombies" with the trailing s. If the value is 1, the text is "You have killed 1 zombie" with no trailing s.

The default section handles all other values for zombies, displaying "You have killed" followed by the number and the word zombies.

The evaluation in the case sections of a switch statement can be only for equality. There's no way to test relational operators or Boolean operations. If one of the case values matches the expression, execution jumps to those statements and continues to the end of the switch block unless a break statement is encountered. If nothing matches, execution branches to the optional default statement. If there is no default and no matching value, execution falls through the switch statement, and the statement ends.

> It's good programming practice to have a default case in switch statements even when you don't have a reason to employ one. The default can be used to display an error when a value defies your expectation and doesn't match any of the case sections.

In the preceding example, each case section ends with a break statement that exits the switch statement. If there is no break statement at the end of a case section, execution falls through to the next case, and its section is executed also. Although it comes in handy in limited situations to execute multiple cases, in most situations you will want a break ending each section.

The BadTeacher program in Listing 6.7 uses a switch statement to deliver a custom comment to a student in response to the grade received on a test.

# LISTING 6.7 The Full Text of BadTeacher.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5:     char grade;
6:     std::cout << "Enter your letter grade (ABCDF): ";
```