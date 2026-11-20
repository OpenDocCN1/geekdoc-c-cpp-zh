```
jshell> /set feedback verbose
|  Feedback mode: verbose

jshell> int x = 10
x ==> 10
|  created variable x : int

jshell> int cube(int y) {return y * y * y;}
|  created method cube(int)

jshell> cube(x)
$3 ==> 1000
|  created scratch variable $3 : int

jshell> x = 5
x ==> 5
|  assigned to x : int

jshell> cube(x)
$5 ==> 125
|  created scratch variable $5 : int

jshell>
```

Notice the additional feedback indicating that

+   - variable $x was created,
+   - variable $3 was created on the first call to cube—JShell refers to the implicit variable as a scratch variable,
+   - an int was assigned to the variable x, and
+   - scratch variable $5 was created on the second call to cube.

# Feedback Mode concise

Next, we /reset the session then set the feedback mode to concise and repeat the preceding session:

```
jshell> /set feedback concise
jshell> int x = 10;
jshell> int cube(int y) {return y * y * y;}
jshell> cube(x)
$3 ==> 1000
jshell> x = 5
jshell> cube(x)
$5 ==> 125
jshell>
```

As you can see, the only feedback displayed is the result of each call to cube. If an error occurs, its feedback will also be displayed.

# Feedback Mode silent

Next, we /reset the session then set the feedback mode to silent and repeat the preceding session: