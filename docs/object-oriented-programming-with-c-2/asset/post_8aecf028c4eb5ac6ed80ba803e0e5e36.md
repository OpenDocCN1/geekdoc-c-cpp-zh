
```cpp
char name[20];
float salary;
};
int main(void)
{
emp e[10];
int i, n;
cout << "Enter no. of employees [1-10]\n";
cin >> n;
cout << "\n Enter" << n << " employees' details \n";
for ( i = 0; i < n; i++)
cin >> e[i].empno >> e[i].name >> e[i].salary;
cout << "\n Employees' details \n";
for ( i = 0; i < n; i++)
cout << e[i].empno << e[i].name << e[i].salary << "\n";
return 0;
}
```

### Input-Output:

Enter no. of employees [1-10]
2
Enter 2 Employees' details
121 Nishi 35000
122 Harsha 29000
Employees' details
121 Nishi 35000
122 Harsha 29000

### Explanation

In Program 10.4, e is declared to be an array of emp type, maximum 10 employees' details can be stored in it. The variable n is to collect the no. of employees which should lie between 1 and 10 inclusive. i ranges from 0 to n-1 in the for loop usage, thereby selecting each employee one by one. After accepting the no. of employees to be stored in e into the variable n, n employees' details are accepted and they are displayed by the program segments:

```
for ( i = 0; i < n; i++)
cin >> e[i].empno >> e[i].name >> e[i].salary;
```

and

```
for ( i = 0; i < n; i++)
cout << e[i].empno << e[i].name << e[i].salary << "\n";
```

respectively.

## Initialization of arrays of structures:

Just as we initialize arrays of built-in type, we can initialize arrays of structure also. Program 10.5 illustrates initializing the elements of arrays of structures:

### Program 10.5 To Illustrate Initialization of Arrays of Structures

```cpp
#include <iostream.h>
#include <iomanip.h>
struct emp
{
 int empno;
 char name[20];
 float salary;
};
int main(void)
{
 emp e[2] = { (121, "Nishu", 2345),
 (122, "Harshith", 23498)};
 cout << "Employee details \n";
 for(int i = 0; i < 2; i++)
 cout << setw(6) << e[i].empno << setw(15) << e[i].name <<
 setw(9) << e[i].salary << "\n";
 return 0;
}
```

### Input-Output:

Employee details
121 Nishu 2345
122 Harshith 23498

Suppose we have a list of employees' details and we are to search for an employee in the list with the help of the value of any field (like empno, name) of the employees' details. Here, in the program that we develop, we use the concept of array of structures to store the employees' details and a variable of appropriate type to collect the field value and employ the procedure for searching the required employee in the list of employees. Program 10.6 accomplishes the task.

### Program 10.6 To Search for an Employee in a List of Employees

```cpp
#include <iostream.h>
#include <string.h>
struct emp
{
 int empno;
 char name[20];
 float salary;
};
int main(void)
{
 emp e[10];
 int i, n, flag;
 char sname[20];

 cout << "Enter the no. of employees \n";
 cin >> n;

 cout << "Enter" << n << " employees' details \n";
 for (i = 0; i < n; i++)
     cin >> e[i].empno >> e[i].name >> e[i].salary;
 cout << "Enter name of the employee to be searched \n";
 cin >> sname;

 cout << n << " employees' details \n";
 for (i = 0; i < n; i++)
     cout << e[i].empno << e[i].name << e[i].salary << "\n";

 cout << "\n Enter the name of the employee to be searched \n";
 cout << sname;

 // Searching begins

 flag = 0;
 for (i = 0; i < n; i++)
 if (strcmp(e[i].name, sname)==0)
 {
     flag = 1;
     break;
 }

 // Searching ends

 if (flag == 1)
     cout << "found";
 else
     cout << "Not found";

 return 0;
}
```

### Input-Output:

Enter the no. of employees
3
Enter 3 employees' details
121 Nishu 23000
122 Harsha 45000
123 Darshan 32000

3 employees' details
121 Nishu 23000
122 Harsha 45000
123 Darshan 32000
Enter the name of the employee to be searched
Nishu found

### Explanation

In Program 10.6, `e` is declared to be an array of `emp` type and of size 10. It is to store a list of employees. Maximum 10 employees’ details can be accepted into it. `sname` is declared to be an array of `char` type and this is to collect the name of an employee to be searched in the list. `i`, `n` and `flag` are declared to be variables of `int` type. `n` is to collect the no. of employees, `i` is to traverse the structure elements and `flag` is to collect 1 (true) or 0 (false) depending on whether the employee being searched is found in the list or not.

After accepting the no. of employees into the variable `n`, `n` employees’ details are accepted into the variable `e`. The list of employees’ details is now available in `e`. The name of the employee to be searched is accepted into the string variable `sname`. Searching for an employee with the name `sname` in the list is accomplished by the following segment of the program:

```
flag = 0;
for( i = 0; i < n; i++)
    if( strcmp(e[i].name, sname)==0)
    {
        flag = 1;
        break;
    }
```

Initially, `flag` is set to 0 (false) assuming that employee with the name in `sname` is not found in the list. The for loop selects each employee one by one and the selected employee’s name is compared with the name in `sname` (note the use of `strcmp()`). If there is found to be a match, `flag` is set to 1 (true) and the loop is exited. So `flag` is set to 1 (true) only when a match is found between the name of an employee in the list and `sname`, otherwise `flag` retains 0 (false) only. Thus, the value of `flag` determines whether the employee being searched is found in the list or not. After the searching process, depending on the value of the variable `flag`, the result is displayed.

The concept of array of structures is useful even when we need to arrange a list of records in some order. Suppose we have a list of employees’ details and we are to sort the records in the increasing order of salary, we tend to use an array of `structure` with the structure template having the members like `empno`, `name`, `salary`, `designation`, etc. and work on it. Program 10.7 sorts the employees’ details in the increasing order of salary.

### Program 10.7 To Sort a List of Employees in the Increasing Order of Salary

```cpp
#include <iostream.h>
#include <iomanip.h>
struct emp
{
    int empno;
    char name[20];
    float salary;
};

int main(void)
{
    emp e[10], temp;
    int i, j, n;

    cout << "Enter no. of employees [1-10]\n";
    cin >> n;

    cout << "Enter" << n << "employees' details \n";
    for ( i = 0; i < n; i++)
        cin >> e[i].empno >> e[i].name >> e[i].salary;

    cout << "Unsorted list of employees' details \n";
    for ( i = 0; i < n; i++)
    {
        cout << setw(6) << e[i].empno << setw(10) << e[i].name <<
        setw(9) << e[i].salary << "\n";
    }

    // sorting begins

    for( i = 0; i < n - 1; i++)
    for( j = i + 1; j < n; j++)
    if ( e[i].salary > e[j].salary)
    {
        temp = e[i];
        e[i] = e[j];
        e[j] = temp;
    }

    // sorting ends

    cout << "sorted List \n";
    for( i = 0; i < n; i++)
    cout << setw(6) << e[i].empno << setw(10) << e[i].name <<
    setw(9) << e[i].salary << "\n";

    return 0;
}
```

### Input-Output:

Enter no. of employees [1-10]
3
Enter 3 employees' details
121 Raghu 20000
122 Nishu 23000
123 Ashok 34000
Unsorted list of employees' details
121 Raghu 20000
122 Nishu 23000
123 Ashok 34000

| Sorted List | | |
|---|---|---|
| 121 | Raghu | 20000 |
| 122 | Nishu | 23000 |
| 123 | Ashok | 34000 |

### Explanation

In Program 10.7, e is declared to be an array of emp type with size 10. Maximum 10 employees' details can be accepted and stored in it. So e is to store the details of a list of employees, which are to be sorted in the increasing order of salary. temp is also declared to be a variable of emp type and it is used to temporarily collect details of an employee during the process of sorting. i, j and n are declared to be variables of int type. i and j are to traverse the structure elements and n is to collect the no. of employees.

After accepting the no. of employees into the variable n, details of n employees are accepted into the array variable e and are displayed. The employee records are sorted in the increasing order of salary by the following segment of the program:

```
for( i = 0; i < n - 1; i++)
    for ( j = i + 1; j < n; j++)
        if ( e[i].salary > e[j].salary)
        {
            temp = e[i];
            e[i] = e[j];
            e[j] = temp;
        }
```

### Sorting proceeds as follows:

When i takes 0, first employee in the list is selected. Salary of the first employee is compared with that of the remaining employees. The remaining employees are selected by the inner loop. j ranges from 1 to n - 1. If needed, employees records being compared are interchanged. When the inner loop completes, employee record with the lowest salary is made available in the first position, i.e. e[0]. When i takes 1, the second employee is selected, his salary is compared with that of the remaining employees. During the process, if needed, two employees records being compared are interchanged. When the inner loop completes, employee record with the second lowest salary is made available in the second position of the array, i.e. e[1]. This is repeated till the outer loop completes.

## Arrays within structures:

We have already explored the need for and the possibility of using arrays within structures. In the previous programs, we used an array of char type as a member of emp to store name of an employee. However, the array was treated in its entirety. The array name was used to refer to the entire sequence of characters forming a name.

Now, let us try to make an array of int type as a member of a structure, where we need to deal with each integer value of the array. Suppose we need to maintain a list of students' details (reg-no, name, marks in five subjects), the structure template definition will be as follows:

```
struct student
{
    int regno;
    char name[20];
    int marks[5];
};
```
