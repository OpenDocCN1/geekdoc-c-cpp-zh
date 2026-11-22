The SystemMenu() function works in a similar way to MainMenu(), using the array system_table to jump to the Dir(), Delete(), and ReturnToMain() functions. Before system menu is launched, the user is prompted for a password (PASSWORD). If the password is wrong, a message is displayed and control is returned to the MainMenu() calling function, which, in turn, returns zero to the while loop in main().

Choosing 2 from the user menu displays the password-controlled system menu. The following shows the menu after the correct password has been entered:

```
System Menu
Enter the password before continuing!...
PASSWORD
Enter a number:
1: dir
2: delete everything
3: back to main menu
```

# UNDERSTANDING STATIC SECURITY ANALYSIS

It is difficult to anticipate how an attacker will attack a program. Attackers are cunning and devious, taking advantage of any weakness in your code. Writing a series of runtime tests or debugging an application will not help find many weaknesses. At best, using such methods, you can test only what is actually executed, with some kinds of threats being impossible to test for.

Static security analysis differs from standard debugging in that it analyzes the code without executing it. Every possible code path is examined, even those that are never executed by any of your tests.

Running a Static Security analysis on Listing 5-1 reports the following error messages. The problems could be used as a vehicle for a security attack.

+   main.c(28): error #12329 — specify field width in format specifier to avoid buffer overflow on argument 2 in call to scanf.
+   main.c(38): error #12305 — unvalidated value is received from call to an external function at (file:main.c line:37), which can be used in index expression of system_table.
+   main.c(59): error #12305 — unvalidated value is received from call to an external function at (file:main.c line:58), which can be used in index expression of user_table.

Someone could attack the code as follows:

+   By using invalid user input to bypass the system menu password — If you enter a number higher than 3 in the user menu, the functions from the system menu are executed. A password is not even requested!

```
What would you like to do?
Enter a number:
1: run Notepad
2: go to system menu
3: quit
5
SYSTEM: here we would launch Del
```