Output:
15 20 25 30 35 40 45 50

# Q9. Write a program to demonstrate the use of labeled break.

Ans.

```
class Program9 {
public static void main(String[] args) {
int i = 0;
breaking:
while (true)
{
if (i > 50)
{
break breaking;
}
System.out.print(i+" ");
i=i+10;
}
}
}
```

Execution:
D:\code\chapter 4>javac Program9.java
D:\code\chapter 4>java Program9

Output:
10 20 30 40 50

# Q10. Write a program to display natural number up to 20.

Ans.

```
//Program to display natural numbers up to 20
class Program10
{
public static void main(String args[])
{
for (int i=1; i<=20; i++)
System.out.print(" "+i);
}
}
```

Execution:
D:\code\chapter 4>javac Program10.java
D:\code\chapter 4>java Program10

Output:
1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20