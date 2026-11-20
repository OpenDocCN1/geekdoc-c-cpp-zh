```
```
jshell> /history
System.out.println("Welcome to Java Programming!")
System.out.print("Welcome to Java Programming!")
int number1
int number1 = 45
number1 = 45
int sum = number1 + number2
/history
jshell>
```
```

# Fixing the Error

JShell makes it easy to fix a prior error and re-execute a snippet. Let's fix the preceding error by first declaring number2 with the value 72:

```
```
jshell> int number2 = 72
number2 ==> 72
jshell>
```
```

Subsequent snippets can now use number2—in a moment, you'll re-execute the snippet that declared and initialized sum with number1 + number2.

# Recalling and Re-executing a Previous Snippet

Now that both number1 and number2 are declared, we can declare the int variable sum. You can use the up and down arrow keys to navigate backward and forward through the snippets and JShell commands you've entered previously. Rather than retyping sun's declaration, you can press the up arrow key three times to recall the declaration you typed previously. JShell recalls your prior inputs in reverse order—the last line of text you typed is recalled first. So, the first time you press the up arrow key, the following appears at the jshell> prompt:

```
```
jshell> int number2 = 72
```
```

The second time you press the up arrow key, the /history command appears:

```
```
jshell> /history
```
```

The third time you press the up arrow key, sum's prior declaration appears:

```
```
jshell> int sum = number1 + number2
```
```

Now you can press Enter to re-execute the snippet that declares and initializes sum:

```
```
jshell> int sum = number1 + number2
sum ==> 117
jshell>
```
```

JShell adds the values of number1 (45) and number2 (72), stores the result in the new sum variable, then shows sum's value (117).

# 25.3.4 Listing and Executing Prior Snippets

You can view a list of all previous valid Java code snippets with JShell's /list command—JShell displays the snippets in the order you entered them: