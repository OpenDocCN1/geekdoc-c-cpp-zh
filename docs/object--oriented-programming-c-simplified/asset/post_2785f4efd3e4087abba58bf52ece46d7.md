
```cpp
void input(char n[15], float s)
{
 strcpy(ename, n);
 sal = s;
}

float getsal( )
{
 return sal;
}

char * getname( )
{
 return ename;
}

void main( )
{
 Emp e1;
 clrscr( );
 e1.input("HARI", 26000);
 Emp e2;
 e2.input("VIJAY",30000);
 if(e1.getsal( ) > e2.getsal( ))
 cout<<e1.getname( ) << " 's salary is higher \n";
 else
 cout<<e2.getname( ) << " 's salary is higher \n";
 getch( );
}
```

VIJAY 's salary is higher

### EXPLANATION :
The class `Emp` has two data members' `ename` and `sal`. We wish to compare salary of two employees. We initially assign the name and salary to both the employee's which are represented by two object `e1` and `e2`. The two data members are `private` we cannot use them inside the `main`. Writing them `public` will defy the purpose of data hiding so we have made `public` member function `getsal` and `getname` which returns the values of these data member. In the `if` condition `e1.getsal( )` returns the salary of object `e1` and `e2.getsal( )` returns the salary of `e2`. The salary is compared and appropriate result is displayed.

## 6.5 PROGRAMMING EXAMPLE (PART-2)

```cpp
/*PROG 6.17 DEMO OF ARRAY WITHIN CLASS, INPUT AND DISPLAY */
#include <iostream.h>
#include <conio.h>
#define S 5 // condition compilation (MACRO)
class demo_Arr
{
 int arr[S];
 public :
 void input ()
 {
 for(int i = 0; i<S; i++ )
 {
 cout << "\n Enter arr[" << i << "]element :=";
 cin >> arr[i];
 }
 }
 void show( )
 {
 cout << "\nARRAY ELEMENTS ARE \n";
 for(int i = 0; i<S; i++ )
 cout << "\n arr[" << i << "] :-" << arr[i] << endl;
 }
};
 void main( )
 {
 demo_Arr obj;
 clrscr ( );
 obj.input ( );
 obj.show ( );
 getch ( );
 }
```

### OUTPUT :
Enter arr[0]element := 10
Enter arr[1]element := 11
Enter arr[2]element := 12
Enter arr[3]element := 13
Enter arr[4]element := 14

ARRAY ELEMENTS ARE
arr[0] :- 10
arr[1] :- 11
arr[2] :- 12
arr[3] :- 13
arr[4] :- 14

### EXPLANATION :
Working with arrays in class is simple as can be seen from the above program. We declare array of size S as private data member of class demo_Arr. Through 'input' we take elements from the user and store into array 'arr'. With the help of 'show' function we display the array values. Initialization and construction of dynamic array is shown in the next chapter through constructor.

```cpp
/*PROG 6.18 SORTING OF ARRAY ELEMENTS */
#include <iostream.h>
#include <conio.h>
#define S 5
class demoArr
{
int arr[S];
public :
void input( )
{
for(int i=0;i<S;i++ )
{
cout << "\nEnter arr[" << i << "]element := ";
cin >> arr[i];
}
}
void show( )
{
cout << "\nARRAY ELEMENTS ARE GIVEN HERE \n";
for(int i=0;i<S;i++ )
{
cout << "arr[" << i << "] = " << arr[i] << endl;
}
void sort()
{
int i,j,t;
for(i=0; i<S; i++ )
for(j=i+1; j<S; j++ )
if(arr[i] > arr[j])
{
t=arr[i];
arr[i]=arr[j];
arr[j]=t;
}
show( )
};
void main( )
{
clrscr( );
demoArr obj;
obj.input( );
obj.show( );
cout << "SORTED ARRAY IS SHOWN HERE\n";
obj.sort( );
getch( );
}
```

### OUTPUT :
Enter arr[0]element := 45
Enter arr[1]element := 23
Enter arr[2]element := 90
Enter arr[3]element := 15
Enter arr[4]element := 67

ARRAY ELEMENTS ARE GIVEN HERE
arr[0] := 45
arr[1] := 23
arr[2] := 90
arr[3] := 15
arr[4] := 67

SORTED ARRAY IS SHOWN HERE
ARRAY ELEMENTS ARE GIVEN HERE
arr[0] :- 15
arr[1] :- 23
arr[2] :- 45
arr[3] :- 67
arr[4] :- 90

### EXPLANATION :
Sorting means arrangement of array elements in either ascending order or descending order. In the program we sort the array in ascending order.

In order to understand the logic behind the program we take 5 elements of array and trace the logic as :

Initial

| arr [0] | arr [1] | arr [2] | arr [3] | arr [4] |
|---|---|---|---|---|
| 4 | 0 | 3 | 1 | 2 |

For i = 0, inner in loop for j = 1to j = 4 and it compares a[0] with all other elements of the array i.e., a[1], a[2], a[3] and a[4]. If any of the element is greater than a[0] then both the elements are swapped . For example, a[0] is 4 and a[1] is 0 if condition turns out to be true then a[0] and a[1] are swapped . Now array becomes :

| arr [0] | arr [1] | arr [2] | arr [3] | arr [4] |
|---|---|---|---|---|
| 4 | 0 | 3 | 1 | 2 |

```
if (arr[0] > arr[1])
t = arr[0] = 4
arr[0] = arr[1] = 0
arr [1] = t = 4
```

| arr [0] | arr [1] | arr [2] | arr [3] | arr [4] |
|---|---|---|---|---|
| 0 | 4 | 3 | 1 | 2 |

```
if (arr [1] > arr [2])
t = arr [1] = 4
arr [1] = arr [2] = 3
arr [2] = t = 4
```

| arr [0] | arr [1] | arr [2] | arr [3] | arr [4] |
|---|---|---|---|---|
| 0 | 1 | 2 | 3 | 4 |

Figure 6.2. Implementation Logic of Sorting.

So, after the end of the inner for loop array will be look like as shown in above figure, that is second smallest number is at the second place in the array. So, when the outer loop finishes the array will be sorted in ascending order.

```cpp
/* PROG 6.19 REVERSING ARRAY ELEMENTS */
#include <iostream.h>
#include <conio.h>
#define S 5

class demoArr
{
 int arr[S];

public :
 void input()
 {
 for(int i=0;i<S;i++ )
 {
 cout<<"\n ENTER ARRAY["<<i<<"] element :=";
 cin>>arr[i];
 }
 }

void show()
{
 cout<<"\nARRAY ELEMENTS ARE \n";
 for(int i = 0; i<S; i++ )
 cout<<"\narr["<<i<<"] :"<<arr[i]<<endl;
}

void reverse( )
{
 int i,j;
 for(i=0;i<S;i++ )
 for(j=i+1;j<S;j++ )
 {
 arr[i]=arr[i]+arr[j];
 arr[j]=arr[i]-arr[j];
 arr[i]=arr[i]-arr[j];
 }
}
void main()
{
clrscr();
demoArr obj;
obj.input();
obj.show();
cout << "REVERSE";
obj.reverse();
getch();
}
```

### OUTPUT :
ENTER ARRAY[0] element :- 12
ENTER ARRAY[1] element :- 13
ENTER ARRAY[2] element :- 14
ENTER ARRAY[3] element :- 15
ENTER ARRAY[4] element :- 16

ARRAY ELEMENTS ARE
arr[0] :- 12
arr[1] :- 13
arr[2] :- 14
arr[3] :- 15
arr[4] :- 16

REVERSE ARRAY ELEMENTS ARE
arr[0] :- 16
arr[1] :- 15
arr[2] :- 14
arr[3] :- 13
arr[4] :- 12

### EXPLANATION :
In the earlier program of sorting swapping of two array elements was done on the basis of comparison. If we remove this if condition the two elements will be swapped on conditional basis and when one inner loop finishes top elements will be stored at the bottom of the array.

```cpp
/*PROG 6.20 DEMO OF 2-D WITHIN CLASS */
#include <iostream.h>
#include <conio.h>
#define R 2
#define C 3
class demo_arr
{
int arr[R][C];
public :
void input ()
{
int i,j;
for(i=0;i<R;i++ )
for(j=0;j<C;j++ )
{
cout<<" \n Enter arr["<<i<<"]["<<j<<"]element :-=";
cin>>arr[i][j];
}
}
void show()
{
int i,j;
cout<<" \n Array elements are \n";
for(i=0;i<R;i++ )
{
cout<<" \n "<<i+1<<" <-->";
for(j=0;j<C;j++ )
cout<<arr[i][j]<<" \t";
cout<<endl;
}
}
};
void main()
{
clrscr();
demo_arr obj;
obj.input();
obj.show();
getch();
}
```

EXPLANATION : We have simply defined a 2-D array arr of size R by C. Through input function we take elements in the array and through show we display the element.

```cpp
/*DEMO 6.21 SORTING OF EACH ROW OF 2-D ARRAY WITHIN CLASS */

#include <iostream.h>
#include <conio.h>
#define R 2
#define C 4
class demo_arr
{
 int arr[R][C];

public :
 void input()
 {
 int i,j;
 for(i=0;i<R;i++)
 for(j=0;j<C;j++)
 {
 cout<<"\nENTER arr["<<i<<"]["<<j<<"] ELEMENT :=";
 cin>>arr[i][j];
 }
 }

void sort()
{
 int i, j, k, t;
 for(i=0;i<R;i++)
 {
 for(j=0;j<C;j++)
 for(k=j+1;k<C;k++)
 if(arr[i][j]>arr[i][k])
 {
 t=arr[i][j];
 arr[i][j]=arr[i][k];
 arr[i][k]=t;
 }
 }
 show();
 }

void show()
{
 int i,j;
 cout<<"\nARRAY ELEMENTS ARE \n";
 for(i=0;i<R;i++)
 {
 cout<<"\nROW "<<i+1<<"\n";
 for(j=0;j<C;j++)
 cout<<arr[i][j]<<"\t";
 cout<<endl;
 }
 }
};

void main()
{
 clrscr();

 demo_arr obj;
 obj.input();
 obj.show();
 cout<<"\nSORTED ARRAY ELEMENTS ARE \n";
 obj.sort();
 getch();
}
```

### OUTPUT :
ENTER arr[0][0]ELEMENT :- 12

ENTER arr[0][1]ELEMENT :- 45

ENTER arr[0][2]ELEMENT :- 89

ENTER arr[0][3]ELEMENT :- 11

ENTER arr[1][0]ELEMENT := 17
ENTER arr[1][1]ELEMENT := 19
ENTER arr[1][2]ELEMENT := 10
ENTER arr[1][3]ELEMENT := 26
ARRAY ELEMENTS ARE
ROW 1-> 12 45 89 11
ROW 2-> 17 19 10 26
SORTED ARRAY ELEMENTS ARE
ARRAY ELEMENTS ARE
ROW 1-> 11 12 45 89
ROW 2-> 10 17 19 26

EXPLANATION : The logic of sorting a 1-D array was presented earlier. Now assuming each row of a 2-D array as a 1-D array sorting has been done. The second and third loop together performs the sorting and the outer loop does this for all the rows.

```cpp
/* PROG 6.22 SUM OF DIAGONAL ELEMENTS OF A SQUARE MATRIX */
#include <iostream.h>
#include <conio.h>
#define R 3
#define C 3
class sqr_mat
{
int arr[R][C];
public :
void input ( );
int diag_sum( );
void display( );
};
void sqr_mat::input( )
```
