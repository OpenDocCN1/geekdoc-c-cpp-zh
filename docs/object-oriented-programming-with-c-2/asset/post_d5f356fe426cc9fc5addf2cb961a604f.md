
In the process of finding the sum of all the n values, initially sum is set to 0. A for loop is used to select each number in the array and it is added to sum with the statement sum += a[i].
The statement avg = (float) sum/n; on its execution, assigns average value to avg. Note that we have used type-casting to convert sum forcibly to float to get the exact result. Otherwise, the expression (sum/n) produces only integral part of the quotient since both sum and n are integers. Both sum and avg are then displayed.

## Program 8.4 To Find the Minimum and the Maximum in a List of Values

```
#include <iostream.h>
int main(void)
{
 int a[10], i, n, min, max;
 cout << "Enter the number of values 1-10 \n";
 cin >> n;
 cout << "Enter" << n << "values \n";
 for(i = 0; i < n; i++)
 cin >> a[i];
 min = a[0];
 for(i = 1; i < n; i++)
 {
 if (a[i] < min)
 min = a[i];
 }
 max = a[0];
 for(i = 1; i < n; i++)
 {
 if (a[i] > max)
 max = a[i];
 }
 cout << "Minimum in the array = " << min << "\n";
 cout << "Maximum in the array = " << max;
 return 0;
}
```

### Input-Output:

Enter the number of values 1-10
5
Enter 5 values
2 4 6 8 9
Minimum in the array = 2
Maximum in the array = 9

### Explanation

In Program 8.4, a is declared to be an array of int type and of size 10. Maximum 10 values can be accepted into the array. The variable n is to collect the number of values [1–10]. The variables min and max are to collect the minimum and the maximum of the values in the array.

The following program segment is for finding the minimum in the array:

```
min = a[0];
for(i = 1; i < n; i++)
    if (a[i] < min)
        min = a[i];
```

Here, we start with the assumption that the first element in the array a[0] is the least and then we start comparing the remaining elements with the value of min. If any value in the array is found to be less than the value in the variable min, min is overwritten by the value in the array. This is repeated till the array elements exhaust. Ultimately the variable min collects the minimum of the array elements.

The same logic is used to find the maximum in the array and both min and max are displayed.

### To search for a value in a list of values using linear search method:

Suppose we are given a list of values and we need to search for a value in the list. In order to program the task, we should use a one-dimensional array to store the list of values and a plain variable of the appropriate type to store the value to be searched.

If it is the array having the list of values and s is a variable having the value to be searched. To search for s in the array a, we begin comparing s with each of the element starting from the first element till the element s is found or till the list is exhausted. Note that on an average, half the list is traversed during the course of searching. Linear search is also called sequential search.

## Program 8.5 To Search for a Number in a List of Numbers

```
#include <iostream.h>
#include <iomanip.h>
int main(void)
{
 int a[10], n, i, f, s;
 cout << "Enter the no. of numbers \n";
 cin >> n;
 cout << "Enter" << n << "numbers" << "\n";
 for (i = 0; i < n; i++)
 cin >> a[i];
 cout << "Enter the number to be searched \n";
 cin >> s;
 /* searching for s in a begins */
 f = 0;
 for (i = 0; i < n; i++)
 if ( a[i] == s )
 {
 f = 1;
 break;
 }
 /* searching for s in a ends */
 cout << "\n List of elements \n";
 for(i = 0; i < n; i++)
 cout << setw(4) << a[i];
 cout << "\n Element to be searched \n";
 cout << "\n s = " << s << "\n";
 if (f == 1)
 cout << s << " is found";
 else
 cout << s << "is not found";
 return 0;
}
```

### Input-Output:

Enter the no. of numbers
5
Enter 5 numbers
2 3 4 7 9
Enter the number to be searched
5
List of elements
2 3 4 7 9
Element to be searched
s = 5
5 is not found

### Explanation

In Program 8.5, a is declared to be an array of int type of size 10. Maximum 10 values can be read into the array. The variables n, i, s and f are declared to be variables of int type where n is to collect the no. of values to be read into a, which lies within 1 and 10, i is to traverse all the elements of a, s is to collect a value which is to be searched and f is to determine whether s is found in a or not. It acts as a flag variable.

The procedure of searching for s in a is implemented in the following segment of the program:

```
f = 0;
for(i= 0; i < n; i++)
if (a[i] == s)
{
f = 1;
break;
}
```

Before searching begins, f is set to zero with the assumption that s is not available in a. During the course of searching, that is, inside the body of the for loop, if s is found to match with any element in the array, f is set to 1 and the loop is exited. If f takes 1 then it means s is found in a. If f retains 0 we conclude that s is not found in a. The value of f would thus tell us whether s is found in a or not.

### Sorting a list of values:

Very often we will be required to arrange the values in a list either in the increasing order or in the decreasing order. The procedure of arranging the list of values in the specified order is called sorting.

Program 8.6 sorts a list of values of int type in the increasing order.

## Program 8.6 To Sort A List Of Numbers

```
#include <iostream.h>
int main(void)
{
 int a[10], n, i, j, t;
 cout << "Enter the no. of numbers \n";
 cin >> n;
 cout << "Enter "<< n <<" numbers \n";
 for(i = 0; i < n; i++)
 cin >> a[i];
 cout << "Unsorted list \n";
 for(i = 0; i < n; i++)
 cout << a[i] << " ";
 // sorting begins
 for(i = 0; i < n; i++)
 for(j = i + 1; j < n; j++)
 if (a[i] > a[j])
 {
 t = a[i];
 a[i] = a[j];
 a[j] = t;
 }
 // sorting ends
 cout << "Sorted list \n";
 for(i = 0; i < n; i++)
 cout << a[i] << " ";
 return 0;
}
```

### Input-Output:

Enter the no. of numbers
5
Enter 5 numbers
2 4 3 7 6
Unsorted List
2 4 3 7 6
Sorted list
2 3 4 6 7

### Explanation

In Program 8.6, a is declared to be an array of type int and of size 10. The variables n, i, j and t are declared to be variables of int type. n is to collect the no. of values into the array a. The value of n has to lie between 1 and 10. i and j are to traverse the elements of the array a. t is to collect a value in the array temporarily during the course of sorting.

After accepting a value for n, n integer values are accepted into the array a. The given list (unsorted) is displayed. The list is then sorted by the following program segment:

```
for ( i = 0; i < n; i++)
    for ( j = i + 1; j < n; j++)
        if ( a[i] > a[j] )
        {
            t = a[i];
            a[i] = a[j];
            a[j] = t;
        }
```

Here, when i takes 0, the first value in the array is selected. It is compared with the remaining values of the array, which is selected by j (j ranges from 1 to n-1). If necessary, two values being compared are interchanged. This produces the first least value. The first least value is placed in the location a[0], that is, in a[0].

When i takes 1, second value in the list is taken. It is compared with the remaining values of the list, which are taken by j (j now ranges from 2 to n-1). If necessary, two values being compared are interchanged. This produces the second least value. The second least value is placed in the location a[1], that is, in a[1]. This process continues till the entire array is sorted.

## 8.4 Multidimensional Arrays

An array with more than one subscript is generally called a multidimensional array. We can think of arrays of two dimensions (2-d arrays), arrays of three dimensions (3-d arrays), arrays of four dimensions (4-d arrays) and so on. We do require these in real life situations.

### 8.4.1 Two-dimensional Arrays (2-d arrays)

An array with two subscripts is termed as two-dimensional array. A two-dimensional array can be thought of as a group of one or more one-dimensional array(s), all of which share a common name (2-d array name) and are distinguishable by subscript values. So, a two-dimensional array is essentially, an array of one-dimensional arrays. We know that a one-dimensional array can store a row of elements, so, a two-dimensional array enables us to store multiple rows of elements, that is, a table of values or a matrix. For this reason two-dimensional arrays are very much associated with matrices and have turned out to be the perfect data structures for storing matrices.

### Declaration of two-dimensional arrays:

The syntax of declaring a two-dimensional array is as follows:

```
data-type variable-name[rowsize] [colsize];
```

data-type refers to any valid C++ data type, variable-name ( a valid C++ identifier) refers to the name of the array, rowsize indicates the no. of rows and colsize indicates the no. of elements in each row.
