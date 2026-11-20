```
jshell> 45
$1 ==> 45
jshell> 72
$2 ==> 72
jshell>
```

Next, begin typing the if statement:

```
jshell> if ($1 < $2) {
...>
```

JShell knows that the if statement is incomplete, because we typed the opening left brace, but did not provide a body or a closing right brace. So, JShell displays the continuation prompt ...> at which you can enter more of the control statement. The following completes and evaluates the if statement:

```
jshell> if ($1 < $2) {
...> ...
...> System.out.printf("%d < %d%n", $1, $2);
...> ... }
45 < 72
jshell>
```

In this case, a second continuation prompt appeared because the if statement was still missing its terminating right brace (}). Note that the statement-terminating semicolon (;) at the end of the System.out.printf statement in the if's body is required. We manually indented the if's body—JShell does _not_ add spacing or braces for you as IDEs generally do. Also, JShell assigns each multiline code snippet—such as an if statement—only one snippet ID. The list of snippets is now:

```
jshell> /list
1 : 45
2 : 72
3 : if ($1 < $2) {
System.out.printf("%d < %d%n", $1, $2);
}
jshell>
```

# 25.3.10 Editing Code Snippets

Sometimes you might want to create a new snippet, based on an existing snippet in the current JShell session. For example, suppose you want to create an if statement that determines whether $1 is greater than $2. The statement that performs this task

```
if ($1 > $2) {
System.out.printf("%d > %d%n", $1, $2);
}
```

is nearly identical to the if statement in Section 25.3.9, so it would be easier to edit the existing statement rather than typing the new one from scratch. When you edit a snippet, JShell saves the edited version as a new snippet with the next snippet ID in sequence.