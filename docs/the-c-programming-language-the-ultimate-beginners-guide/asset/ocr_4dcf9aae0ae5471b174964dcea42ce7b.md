The user is prompted to type an integer value. The value is displayed at line 9. At line 10, an $if$ statement evaluates that value. If the value is greater than 10, line 11 is executed. Otherwise, line 11 is skipped. Now build and run this code.

Type in any integer value. For the sake of this example, we’ll type in the number 50. As you can see, it worked. The output displays the $printf$ statement indicated at line 11. Now try typing a value that is lesser than 10. As you can see, the program terminates and line 11 is ignored.

An if statement is traditionally formatted differently from other statements. It is split between two or more lines. The first line sets the $if$ condition in parenthesis. If that condition is evaluated as true, the next line is executed. Actually, it is just one statement split between two lines. See how the semi-colon is at the end of line 11 and not at line 10.

You could also write it as a single line, but that’s uncommon. More common is to enclose the statements belonging to if in curly brackets like this:

```
1  #include <stdio.h>
2  
3  int main();
4  {
5      int a;
6  
7      printf("Type an integer: ");
8      scanf("%d",&a);
9      printf("You typed %d.\n",a);
10     if(a > 10)
11     {
12         printf("%d is greater than 10.\n",a);
13     }
14 
15     return(0);
16 }
17
```

This format is actually required when more than one statement is executed based on the $if$ condition. For example, let’s move line 9 of the code down to line 12. Save, build, and run the code.

```
1  #include <stdio.h>
2  
3  int main();
4  {
5      int a;
6  
7      printf("Type an integer: ");
8      scanf("%d",&a);
9      if(a > 10)
```