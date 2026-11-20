

## 程序 # 29

编写一个程序，打印以下数列：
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

## 程序 # 30

编写一个程序，打印以下数列：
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

## 程序 # 31

编写一个程序，打印以下数列：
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

## 程序 # 32

编写一个程序，确定任意数字的幂数列，例如：
2 的幂数列是 4, 8, 16, 32, 64, ______
3 的幂数列是 9, 27, 81, ______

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

## 程序 # 33

编写一个程序，打印 1 到 10 的自然数及其阶乘数列。例如，1 1 2 2 3 6 4 24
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

## 程序 # 34

编写一个程序，显示 1 到 500 之间的所有阿姆斯特朗数。如果一个数的各位数字立方和等于该数本身，则该数称为阿姆斯特朗数。例如，153 = (1 * 1 * 1) + (5 * 5 * 5) + (3 * 3 * 3)。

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

## 程序 # 35

编写一个程序，显示直到指定限制的合数数列。当一个数能被超过两个数整除时，则称为合数。例如 4, 6, 8, 10, 12, -----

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

## 程序 # 36

编写一个程序，打印以下输出：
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

## 程序 # 37

编写一个程序，打印以下输出：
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

## 程序 # 38

编写一个程序，打印以下输出：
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

## 程序 # 39

使用 ASCII 表中的数字，编写一个程序，打印以下输出：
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

## 程序 # 40

编写一个程序，打印以下输出：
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

## 程序 # 41

编写一个程序，打印以下输出：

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

## 程序 # 42

编写一个程序，打印以下输出：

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

## 程序 # 43

编写一个程序，打印以下输出：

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

## 程序 # 44

编写一个程序，打印以下输出：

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

## 程序 # 45

编写一个程序，打印以下输出：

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

## 程序 # 46

编写一个程序，打印以下输出：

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

## 程序 # 47

编写一个程序，在屏幕上绘制一个矩形。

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

gotoxy 函数用于将光标或程序控制从当前位置转移到屏幕上的指定位置。该函数的第一个参数表示列值，第二个参数表示行值。gotoxy 函数将在第 # 8 章中详细介绍。

