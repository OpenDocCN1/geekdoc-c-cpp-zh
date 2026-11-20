If you want to return immediately to the JShell prompt, rather than clicking Accept, you could click Exit to execute the edited snippet and close JShell Edit Pad. Clicking Cancel closes JShell Edit Pad and discards any changes you made since the last time you clicked Accept, or since JShell Edit Pad was launched if you have not yet clicked Accept.

When you change or create multiple snippets then click Accept or Exit, JShell compares the JShell Edit Pad contents with the previously saved snippets. It then executes every modified or new snippet.

# Adding a New Snippet Via JShell Edit Pad

To show that JShell Edit Pad does, in fact, execute snippets immediately when you click Accept, let’s change $1’s value to 100 by entering the following statement following the if statement after the other code in JShell Edit Pad:

```
$1 = 100
```

and clicking Accept (Fig. 25.3). Each time you modify a variable’s value, JShell immediately displays the variable’s name and new value:

```
jshell> /edit 3
$1 ==> 100
```

Click Exit to close JShell Edit Pad and return to the jshell> prompt.

![](bbox=[0.3, 0.46, 0.7, 0.58])

# Fig. 25.3 | Entering a new statement following the if statement in JShell Edit Pad.

The following lists the current snippets—notice that each multiline if statement has only one ID:

```
jshell> /list
   1 : 45
   2 : 72
   3 : if ($1 < $2) {
         System.out.printf("%d < %d%n", $1, $2);
       }
   4 : if ($1 > $2) {
         System.out.printf("%d > %d%n", $1, $2);
       }
   5 : $1 = 100

jshell>
```

6. We could have made this an if...else statement to show output when the condition is false, but this section is meant to be used with Chapter 2 where we introduce only the single-selection if statement.