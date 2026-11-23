# DISPLAY 3.7 A Menu (part 2 of 2)

```
//here.
break;
case 4:
    cout << "End of Program.\n";
    break;
default:
    cout << "Not a valid choice.\n"
         << "Choose again.\n";
}
} while (choice != 4);

return 0;
}
```

# Sample Dialogue

Choose 1 to see the next homework assignment.
Choose 2 for your grade on the last assignment.
Choose 3 for assignment hints.
Choose 4 to exit this program.
Enter your choice and press Return: 3

Assignment hints:
Analyze the problem.
Write an algorithm in pseudocode.
Translate the pseudocode into a C++ program.

Choose 1 to see the next homework assignment.
Choose 2 for your grade on the last assignment.
Choose 3 for assignment hints.
Choose 4 to exit this program.
Enter your choice and press Return: 4
End of Program.

The exact output will depend on the code inserted into the switch statement.

A menu in a restaurant presents a list of alternatives for a customer to choose from. A menu in a computer program does the same thing: It presents a list of alternatives on the screen for the user to choose from. Display 3.7 shows the outline of a program designed to give students information on homework assignments. The program uses a menu to let the student choose which information she or he wants. A more readable way to implement the menu actions is through functions. Functions are discussed in Chapter 4.