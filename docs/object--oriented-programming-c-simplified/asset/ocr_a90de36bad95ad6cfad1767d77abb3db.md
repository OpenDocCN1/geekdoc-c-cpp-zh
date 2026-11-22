# 3.7.3 do-while Loop

The last loop is the do-while loop. Its syntax is as follows :

```
```
do
{
Statements;
Statements;
Statements;
.........;
.........;
} while (condition);
```
```

It is similar to while loop with the difference that condition is checked at the end, instead of checking it at the beginning.

```
```
/**PROG 5.35 DEMO OF DO-WHILE LOOP*/

#include<iostream.h>
void main( )
{
int t=1;
do
{
cout << t << endl;
t ++ ;
}while(t <= 15);
}

OUTPUT :
1
2
3
4
5
6
7
8
9
10
```
```