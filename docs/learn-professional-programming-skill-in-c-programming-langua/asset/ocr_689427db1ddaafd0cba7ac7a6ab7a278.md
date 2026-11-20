```
{
c[entry] = b[i];
entry++;
check = 0;
} //end of if(check == 10)
} //end of for loop j
} //end of for loop i
//now sort the union array in ascending order
for(i = 0; i <= entry - 1; i++)
for(j = 0; j <= entry - 2; j++)
if(c[j] > c[j+1])
{
temp = c[j];
c[j] = c[j+1];
c[j+1] = temp;
} //end of if
for(i = 0; i <= entry-1; i++) //now display the union of a and b
cout<<c[i]<<" ";
}//end of function array_union
```

# Program # 26

Write a program that finds the intersection between the two arrays.

# Program

```
#include<iostream>
#include<conio.h>
using namespace std;
//to define the sizes of arrays
#define size1 10
#define size2 10
#define size size1 + size2
void read_array1(int []); //Declare prototype of the first function
//Declare prototype of the second function that read second array
void read_array2(int []);
//Declare prototype of the function that finds the intersection
void array_intersection(int [], int [], int []);
```