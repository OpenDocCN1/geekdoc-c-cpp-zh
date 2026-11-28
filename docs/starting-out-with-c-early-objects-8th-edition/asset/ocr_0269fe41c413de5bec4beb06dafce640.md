statements that follows it. These statements will then always execute. For example, notice what would have happened in Program 4-2 if the if statement had been prematurely terminated with a semicolon, as shown here.

```
```cpp
if (average == 100); // Error. The semicolon terminates
{ // the if statement prematurely.
    cout << "Congratulations! ";
    cout << "That's a perfect score!\n";
}
```
```

# Output of Revised Program 4-2 with Example Input Shown in Bold

Enter 3 test scores and I will average them: 80 90 70[Enter]
Your average is 80.0
Congratulations! That's a perfect score!

Because the if statement ends when the premature semicolon is encountered, the cout statements inside the braces are no longer part of it. Therefore, they always execute, regardless of whether average equals 100 or not. This erroneous version of Program 4-2 can be found on the book's companion website as Program 4-2B.

NOTE: Indentation and spacing are for human readers of a program, not the computer. Even though the cout statements inside the braces in the above example are indented, the semicolon still terminates the if construct.

# Don't Forget the Braces

If you intend to conditionally execute a block of statements rather than just one statement with an if statement, don't forget the braces. Without a set of braces, the if condition only determines whether or not the very next statement will be executed. Any following statements are considered to be outside the if statement and will always be executed. For example, notice what would have happened in the original Program 4-2 if the braces enclosing the two cout statements had been omitted.

```
```cpp
if (average == 100)
    cout << "Congratulations! "; // There are no braces.
    cout << "That's a perfect score!\n"; // This is outside the if.
```
```

# Output of Program 4-2 Revised a Second Time with Example Input Shown in Bold

Enter 3 test scores and I will average them: 80 90 70[Enter]
Your average is 80.0
That's a perfect score!

With no braces around the set of statement to be conditionally executed, only the first of these statements belongs to the if construct. Because the condition in our test case (average == 100) was false, the Congratulations! message was skipped. However the cout statement that prints That's a perfect score! was executed, as it would be every time, regardless of whether average equals 100 or not. This erroneous version of Program 4-2 can be found on the book's companion website as Program 4-2C.