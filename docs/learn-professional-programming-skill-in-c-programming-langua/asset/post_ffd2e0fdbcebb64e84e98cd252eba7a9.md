
## Program # 29

Write a program that prints the following series:
1 -2 3 -4 5 -6 7 -8 9 -10

```cpp
#include<iostream.h>
void main()
{
int i, c;
c = 0;
for(i = 1; i <= 10; i++)
{
if(c == 0)
cout<<i<<" ";
else
cout<<i * (-1)<<" ";
if(c == 0)
c = 1;
else
if(c == 1)
c = 0;
}
getch();
}
```

## Program # 30

Write a program that prints the following series:
1 2 -3 -4 5 6 -7 -8 9 10

```cpp
#include<iostream.h>
void main()
{
int i, c;
c = 0;
for(i = 1; i <= 10; i++)
{
if(c == 0)
cout<<i<<" ";
else
cout<<-i * (-1)<< " ";
if(c == 0 && i % 2 == 0)
c = 1;
else
if(c == 1 && i % 2 == 0)
c = 0;
}
getch();
}
```

## Program # 31

Write a program that prints the following series:
1 2 3 -4 -5 -6 7 8 9 -10 -11 -12

```cpp
#include<iostream.h>
void main()
{
int i, c;
c = 0;
for(i = 1; i <= 12; i++)
{
if(c == 0)
cout<<i<< " ";
else
cout<<i * (-1)<< " ";
if(c == 0 && i % 3 == 0)
c = 1;
else
if(c == 1 && i % 3 == 0)
c = 0;
}
getch();
}
```

## Program # 32

Write a program that determines the series of squares of any number e.g.
The series of squares of 2 is 4, 8, 16, 32, 64, ______
The series of squares of 3 is 9, 27, 81, ______

```cpp
#include<iostream.h>
void main()
{
int n, i, L, fl, power;
cout<<"Enter any number =";
cin>>n;
cout<<"Enter limit =";
cin>>L;
fl = 1;
for(i = 1; i <= L; i++)
{
power = fl * n;
cout<<power<<" ";
fl = power;
}
getch();
}
```

## Program # 33

Write a program that prints the series of Natural Numbers and
their Factorials from 1 to 10. For example, 1 1 2 2 3 6 4 24
5 120______

```cpp
#include<iostream.h>
void main()
{
int i, s = 0, f1 = 1, f2 = 1, j;
long int f = 1;
for(i = 2; i <= 21; i++)
{
if(s == 0)
cout<<i - f1<<" ";
else
if(s == 1)
{
for(j = 1; j <= i - f2; j++)
f = f * j;
cout<<f<<" ";
}
if(s == 0)
{
s = 1;
f2++;
f = 1;
}
else
if(s == 1)
{
s = 0;
f1++;
}
} //end of for i
getch();
}
```

## Program # 34

Write a program that displays all the Armstrong numbers between 1 and 500. If the sum of cubes of each digit of the number is equal to the number itself, then the number is called an Armstrong number. For example, 153 = (1 * 1 * 1) + (5 * 5 * 5) + (3 * 3 * 3).

```cpp
#include<iostream.h>
void main()
{
int digits[3], index, i, r, q, sum = 0, n, j;
for(i = 1; i <= 500; i++)
{
n = i;
index = 0;
while(n >= 1)
{
q = n / 10;
r = n % 10;
digits[index] = r * r * r;
n = q;
index++;
} //end of while
for(j = 0; j < index; j++)
sum = sum + digits[j];
if(sum == i)
cout<<sum<<" ";
sum = 0; //to refresh sum for new addition
index = 0;
} //end of external for loop
getch();
}
```

## Program # 35

Write a program that displays the series of composite numbers up to a specified step. When a number is divisible by more than two digits then it is called a composite number. For example 4, 6, 8, 10, 12, -----

```cpp
#include<iostream.h>
void main()
{
int i, j, n, count;
cout<<"Enter Limit/last digit = ";
cin>>n;
for(i = 1; i <= n; i++)
{
count = 0;
for(j = 1; j <= i; j++)
{
if(i % j == 0)
count++;
} //end of loop j
if(count > 2)
cout<<i<<" ";
} //end of loop i
getch();
}
```

## Program # 36

Write a program that prints the following output:
1
1 2
1 2 3
1 2 3 4
1 2 3 4 5

```cpp
#include<iostream.h>
void main()
{
int i, j;
for(i=1; i<=5; i++)
{
for(j = 1 ; j <= i; j++)
{
cout<<j<<" ";
}
cout<<"\n";
}
}
```

## Program # 37

Write a program that prints the following output:
1
2 1
3 2 1
4 3 2 1
5 4 3 2 1

```cpp
#include<iostream.h>
#include<conio.h>
void main()
{
int i, j, clm, s;
clm = 10;
for(i = 1; i <= 5; i++)
{
for(s = 1; s <= clm; s++)
cout<<" ";
for(j = i; j >= 1; j--)
{
cout<<j;
}
cout<<"\n";
clm--;
}
getch();
}
```

## Program # 38

Write a program that prints the following output:
1 2 3 4 5
1 2 3 4
1 2 3
1 2
1

```cpp
#include<iostream.h>
void main()
{
int i, j;
for(i = 5; i >= 1; i--)
{
for(j = 1; j <= i; j++)
{
cout<<j<<" ";
}
cout<<"\n";
}
}
```

## Program # 39

Using the ASCII table numbers, write a program that prints the following output:
A
A B
A B C
A B C D
A B C D E

```cpp
#include<iostream.h>
void main()
{
 char i, j;
 for(i = 65; i <= 69; i++)
 {
 for(j = 65; j <= i; j++)
 {
 cout<<j<<" ";
 }
 cout<<"\n";
 }
}
```

## Program # 40

Write a program that prints the following output:
*
* * *
* * * * *
* * * * * * *
* * * * * * * * *
* * * * * * * * * * *

```cpp
#include<iostream.h>
void main()
{
int i, j, clm, s;
clm = 30;
for(i = 1; i <= 11; i = i + 2)
{
for(s = 1; s <= clm; s++)
cout<<" ";
for(j = 1; j <= i; j++)
{
cout<<"*";
}
cout<<"\n";
clm--;
}
}
```

## Program # 41

Write a program that prints the following output:

* * * * * * * * * *
  * * * * * * * *
    * * * * * *
      * * * * *
        * * *
          *

```cpp
#include<iostream.h>
void main()
{
int i, j, clm, s;
clm = 30;
for(i = 11; i >= 1; i = i - 2)
{
for(s = 1; s <= clm; s++)
cout<<" ";
for(j = 1; j <= i; j++)
{
cout<<"*" ;
}
cout<<"\n";
clm++;
}
}
```

## Program # 42

Write a program that prints the following output:

*
* * *
* * * * *
* * * * * * *
* * * * * * * * *
* * * * * * * * * * *
* * * * * * * * * * * * *
* * * * * * * * * * *
* * * * * * * * *
* * * * * * * *
* * * * * *
* * * *
* * *
* *
*

```cpp
#include<iostream.h>
void main()
{
    int i, j, clm, s;
    clm = 30;
    for(i = 1; i <= 11; i = i + 2)
    {
        for(s = 1; s <= clm; s++)
        cout<<" ";
        for(j = 1; j <= i; j++)
        {
            cout<<"*";
        }
        cout<<"\n";
        clm--;
    }
    for(i = 9; i >= 1; i = i - 2)
    {
        for(s = 1; s <= clm + 2; s++)
        cout<<" ";
        for(j = 1; j <= i; j++)
        {
        cout<<"*" ;
        }
        cout<<"\n";
        clm++;
    }
}
```

## Program # 43

Write a program that prints the following output:

```
* * * * * * * * * * * * *
* * * *         * * * * *
* * * *         * * * * *
* * *           * * * *
* *             * * *
* *               * *
*                 *
```

```cpp
#include<iostream.h>
void main()
{
int i, j, column, s;
column = 0;
for(i = 6; i >= 1; i--)
{
for(j = 1; j <= i; j++)
cout<<"*"<<" ";
for(s = 1; s <= column; s++)
cout<<" ";
for(j = 1; j <= i; j++)
cout<<"*"<<" ";
column += 4;
cout<<"\n";
}
}
```

## Program # 44

Write a program that prints the following output:

```
*           *
* *       * *
* * *   * * *
* * * * * * * *
* * * * * * * * *
* * * * * * * * * * * * * * * *
```

```cpp
#include<iostream.h>
void main()
{
int i, j, column, s;
column = 20;
for(i = 1; i <= 6; i++)
{
for(j = 1; j <= i; j++)
cout<<"*"<<" ";
for(s = 1; s <= column; s++)
cout<<" ";
for(j = 1; j <= i; j++)
cout<<"*"<<" ";
column -= 4;
cout<<"\n";
}
}
```

## Program # 45

Write a program that prints the following output:

```
    *
  *   *
*   *   *
*   *   *   *
  *   *
    *
      *
```

```cpp
#include<iostream.h>
void main()
{
int i, j, clm1, clm2, s;
clm1 = 10;
clm2 = 4;
for(i = 1; i <= 5; i++)
{
for(s = 1; s <= clm1; s++)
cout<<" ";
for(j = 1; j <= i; j++)
cout<<"*"<<" ";
cout<<"\n";
clm1 -= 2;
}
for(i = 4; i >= 1; i--)
{
for(s = 1; s <= clm2; s++)
cout<<" ";
for(j = 1; j <= i; j++)
cout<<"*"<<" ";
cout<<"\n";
clm2 += 2;
}
}
```

## Program # 46

Write a program that prints the following output:

*
* *
* * *
* * * *
* * *
* *
*

```cpp
#include<iostream.h>
void main()
{
int i, j, column, s;
column = 0;
for(i = 1; i <= 5; i++)
{
for(j = 1; j <= i; j++)
cout<<"*"<<" ";
cout<<"\n";
}
for(i = 4; i >= 1; i--)
{
for(s = 1; s <= column; s++)
cout<<" ";
for(j = 1; j <= i; j++)
cout<<"*"<<" ";
cout<<"\n";
}
}
```

## Program # 47

Write a program that draws a rectangle on the screen.

```cpp
#include<iostream.h>
void main()
{
int i, j, col, row;
col = 32;
row = 11;
for(i = 1; i <= 10; i++)
{
gotoxy(col, 11);
cout<<"**";
gotoxy(col, 15);
cout<<"**";
col = col + 2;
}
for(i = 1; i <= 5; i++)
{
gotoxy(32, row);
cout<<"**";
gotoxy(50, row);
cout<<"**";
row = row + 1;
}
}
```

The function gotoxy is used to transfer the cursor or program control from current position to a specified position on the screen. The first argument of this function indicates the column value and its second argument indicates the row value. The gotoxy function will be covered in details in Chapter # 8.
