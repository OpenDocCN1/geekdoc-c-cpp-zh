Q5. Consider the following code snippet:

```
for(int i=1; i<10; i=i+2) {
System.out.print(i+" ");
}
```

Which of the following is the correct output?

+   A. 1 2 3 4 5 6 7 8 9 10
+   B. 1 3 5 7 9 10
+   C. 1 3 5 7 9
+   D. 2 4 6 8 10

Ans. Option C is correct.

Q6. Which of the following statement is used to exit a loop based on some condition?

+   A. continue
+   B. break
+   C. default
+   D. return

Ans. Option B is correct.

Q7. Which of the following control flow statement is not available in Java?

+   A. switch
+   B. if
+   C. goto
+   D. if-else

Ans. Option C is correct.

Q8. Consider the following code snippet:

```
int i=5;
do
{
system.out.println(i);
}while(i>5);
```

Which of the following is the correct output of the preceding code snippet?

+   A. 5 6
+   B. 5
+   C. Nothing will be displayed
+   D. 5 6 7... up to infinity

Ans. Option B is correct.

# Short Answer Questions

Q1. What are the main differences between while loop and do-while loop?

Ans. Both while loop and do-while loop executes a block of codes repeatedly until the specified condition becomes false. The basic difference between while and do- while loop is that the specified condition is checked in the beginning in case of while loop, whereas in case of do-while loop, the specified condition is checked after execution of the enclosed statements. In case of while loop, it is possible that the code inside the loop will not execute even once, if the condition returns false. Whereas, in case of do-while loop, the loop will execute at least once, because the condition is verified at the end of the loop.