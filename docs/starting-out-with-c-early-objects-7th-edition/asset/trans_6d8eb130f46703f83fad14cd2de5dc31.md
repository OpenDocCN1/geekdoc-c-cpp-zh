

input 所指向的变量。

WARNING: It is critical that the indirection operator * be used in the previous statement. Without it, a1 would store the value entered by the user in a1, as if the value were an address. If this happens, input will no longer point to the number variable in function main. Subsequent use of the pointer will result in erroneous, if not disastrous, results.

When the getNumber function is called, the address of the number variable in function main is passed as the argument. After the function executes, the value entered by the user is stored in number. Next, the doubleValue function is called, with the address of number passed as the argument. This causes number to be multiplied by two.

Pointer variables can also be used to accept array addresses as arguments. Either subscript or pointer notation may then be used to work with the contents of the array. This is demonstrated in Program 10-12.

### 程序 10-12

```
1 // This program demonstrates that a pointer may be used as a
2 // parameter to accept the address of an array. Either subscript
3 // or pointer notation may be used.
4 // (Modified from Gaddis 7th edition)
5 #include <iostream>
6 #include <iomanip>
7 using namespace std;
8
9 // Function prototypes
10 double getTotalsales(double *, int);
11 void showArray(double *, int);
12
13 int main()
14 {
15 const int QUARTERS = 4;
16 double sales[QUARTERS];
17
18 getSales(sales, QUARTERS);
19 cout << fixed << showpoint << setprecision(2);
20 cout << "The total sales for the year are $";
21 cout << getTotalSales(sales, QUARTERS) << endl;
22 cout << endl;
23 return 0;
24 }
25
26 //**************************************************************
27 // Definition of getSales. This function uses a pointer to accept *
28 // the address of an array of doubles. The number of elements in *
29 // the array is passed as an argument to the parameter size. *
30 // The user is asked to enter sales figures for *
31 // The quarter, then stores those figures in the array using *
32 // subscript notation. *
33 //**************************************************************
void getSales(double * array, int size)
{
    for (int count = 0; count < size; count++)
    {
        cout << "Enter the sales figure for quarter "
             << (count + 1) << ": ";
        cin >> array[count];
    }
}

// Definition of totalSales. This function uses a pointer to
// accept the address of an array of doubles whose size is
// passed into the size parameter. The function uses pointer
// notation to access the elements of the array.
double totalSales(double * array, int size)
{
    double sum = 0.0;

    for (int count = 0; count < size; count++)
    {
        sum += *array;
        array++;
    }
    return sum;
}
```

```
Program Output with Example Input Shown in Bold
Enter the sales figure for quarter 1: 1025.08[Enter]
Enter the sales figure for quarter 2: 1145.32[Enter]
Enter the sales figure for quarter 3: 11542.13[Enter]
Enter the sales figure for quarter 4: 14792.06[Enter]
The total sales for the year are 14497.59.
```

Notice that in the getSales function in Program 8-19, even though the parameter array is defined as a pointer, subscript notation is used in the cin statement:

```
cin >> array[count];
```

In the totalSales function, array is used with the indirection operator in the following statement:

```
sum += *array;
```

And in the next statement, the address in array is incremented to point to the next element:

```
array++;
```

NOTE: The two previous statements could be combined into the following statement:

```
sum += *array++;
```

The * operator will first dereference array, then the ++ operator will increment the address in array.

## 10.8 指向常量的指针和常量指针

### 指向常量的指针

You have seen how an item's address can be passed into a pointer parameter, and the pointer can be used to modify the item that was passed as an argument. Sometimes it is necessary to pass the address of a const item into a pointer. When this is the case, the pointer must be defined as a pointer to a const item. For example, consider the following array definition:

```
const int SIZE = 6;
const double payRate[SIZE] = { 18.55, 17.45,
                                 12.85, 14.97,
                                 20.43, 18.99 };
```

In this code, payRate is an array of const doubles. This means that each element in the array is a constant, and the compiler will not allow its value to change. If you attempt to write code that passes the address of payRate into a pointer parameter, the parameter must be declared as a pointer to const double. The following function shows such an example:

```
void displayGrossPay(const double *rate, int size)
{
    // the compiler won't allow rate to be changed
    // or any element of rate to be changed
    for (int count = 0; count < size; count++)
    {
        cout << "Enter hours for employee "
             << (count + 1) << ": ";
        cin >> hours[count];
        grossPay[count] = hours[count] * rate[count];
    }
}
```

In the function header, notice that the rates parameter is defined as a pointer to const double. It should be noted that the word const is applied to the thing that rates points to, not rates itself. This is illustrated in Figure 10-6.

### 图 10-6

![](img/c9f24889fd2f47832bbfd58a740f2229_1034_0.png)

Because rates is a pointer to a const, the compiler will not allow us to write code that changes the thing that rates points to.

When passing the address of a constant into a pointer variable, the variable must be defined as a pointer to a constant. If the word const has been left out of the definition of the rates parameter, a compiler error would have resulted.

### 将非常量参数传递给指向常量的指针

Although a constant's address can be passed only to a pointer to const, a pointer to const can also receive the address of a non-constant item. For example, look at Program 10-13.

### 程序 10-13

```
1 // This program demonstrates a pointer to a const parameter.
2 #include <iostream>
3 using namespace std;
4 
5 void displayValues(const int *, int);
6 
7 int main()
8 {
9 // Array sizes
10 const int SIZE = 6;
11 
12 // Define an array of const ints.
13 const int array1[SIZE] = { 1, 2, 3, 4, 5, 6 };
14 
15 // Define an array of non-const ints.
16 int array2[SIZE] = { 1, 2, 3, 4, 5, 6 };
17 
18 // Display the contents of the const array.
19 displayValues(array1, SIZE);
20 
21 // Display the contents of the non-const array.
```

```
#include <iostream>
using namespace std;

// function prototype
void displayValues(int *, int);

int main()
{
   const int SIZE = 6;
   int numbers[SIZE] = {1, 2, 3, 4, 5, 6};

   displayValues(numbers, SIZE);
   return 0;
}

// The displayValues function uses a pointer
// parameter to display the contents of an array.
void displayValues(int *nums, int size)
{
   cout << "The values are:\n";
   for (int count = 0; count < size; count++)
      cout << *(nums + count) << " ";
   cout << endl;
}
```

### 程序输出

```
1 2 3 4 5
6 7 8 9 10 11 12
```

> NOTE: When writing a function that uses a pointer parameter, and the function is not intended to change the data the parameter points to, it is always a good idea to make the pointer a pointer to const. Not only will this prevent you from writing code that accidentally changes the argument, but the function will be able to accept the addresses of both constant and non-constant arguments.

### 常量指针

In the previous section we discussed pointers to const. That is, pointers that point to const data. You can also use the const keyword to define a constant pointer. Here is the difference between a pointer to const and a const pointer.
- A pointer to const pointer to constant item.
  The data that the pointer points to cannot

