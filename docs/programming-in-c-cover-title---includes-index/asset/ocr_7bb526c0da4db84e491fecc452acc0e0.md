| Col 1 | Col 2 | Col 3 |
|---|---|---|
| scanf("%d",&n);
for(lc=n+1;lc<n; //Initialization missing
sum=sum+lc;
printf("Sum is %d",sum);
} | scanf("%d",&n);
for(lc=1;lc<=n; //Manipulation missing
sum=sum+lc++;
printf("Sum is %d",sum);
} | scanf("%d",&n);
for(lc=n; //Both missing
sum=sum+lc++;
printf("Sum is %d",sum);
} |

The code snippet in Program 3-17 illustrates the effect of presence of a semicolon at the end of for header.

| Line | Prog 3-17.c | Flow chart depicting the flow of control in program | Output window |
| :--- | :--- | :--- | :--- |
| 1 | //Effect of : at end of for header | Start | Enter the value of n 10 |
| 2 | #include<stdio.h> | sum=0 | Sum is 11 |
| 3 | main() | Input value of n | Remarks: |
| 4 | { | lc=1 | • for header is terminated with a semicolon |
| 5 | int n, lc, sum=0; | lc (lc<=n) No | • Semicolon is interpreted as null statement and forms the body |
| 6 | printf("Enter the value of n"); | Yes | • The statement sum=sum+lc; is a statement present next to the statement and thus gets executed only once |
| 7 | scanf("%d",&n); | i.e. Null statement lc=lc+1 | • The value of lc on the termination of loop will be 11 |
| 8 | for(lc=1;lc<=n++); | sum=sum+lc | • This value of lc is added to sum to produce the mentioned output |
| 9 | sum=sum+lc; | Print sum | |
| 10 | printf("Sum is %d",sum); | Stop | |
| 11 | } | | |

Program 3-17 | A program to illustrate the effect of a semicolon at the end of a for header

# 3.3.3.4.2.1.2 while Statement

The general form of a while statement is:

```
while(expression) //\<while header
statement //\<while body
```

The important points about a while statement are as follows:

+   1. The while statement consists of while header and while body.
+   2. The while header consists of keyword while followed by while controlling expression enclosed within the parentheses.
+   3. The controlling expression in while header is mandatory and cannot be skipped.