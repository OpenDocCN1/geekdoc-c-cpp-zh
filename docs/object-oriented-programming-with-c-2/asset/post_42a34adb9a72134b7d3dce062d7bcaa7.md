
```cpp
return is;
}

friend ostream& operator << (ostream& os, date& dt)
{
    os << dt.d << "/" << dt.m << "/" << dt.y;
    return os;
}

};

int main(void)
{
    date dt;

    cout << "Enter a date \n";
    cin >> dt;
    cout << "The date entered is \n";
    cout << dt;

    return 0;
}
```

### Input-Output:

Enter a date
12
3
1998
The date entered is 12/3/1998

### Explanation

In Program 15.7, the class date is defined with three members d, m and y of int type. An object of type date is to store day, month and year of a date. In the class both the insertion operator >> and the extraction operator are overloaded so that they can be used with an object of date type to accept and display a date. Note that both the functions are friends of the class date.

## 15.6 Overloading the Array Subscript Operator []

So far we have used the [ ] operator with arrays to access the individual elements of the arrays. For example, a[5] denotes the 6th element in the one-dimensional array. We are also aware of the fact that the value within the pair of square brackets should be an integer. C++ allows us to overload this operator so that a non-integer can also be specified within the square brackets as subscripts. Since the overloaded [ ] operator is restricted to being considered as a binary operator, it can take only one argument.

### Program 15.8 To Overload [] Operator

```cpp
#include <iostream.h>
#include <string.h>

struct emp
{
 int empno;
 char name[20];
};

class emp_list
{
 private:
 emp *e;
 int n;

 public:
 emp_list(int);
 void get();
 void display();
 char * operator [] (int);
 int operator [] (char * ename);
};

emp_list :: emp_list(int m)
{
 n = m;
 e = new emp[n];
}

void emp_list :: get()
{
 int i;
 for(i = 0; i < n; i++)
 cin >> e[i].empno >> e[i].name;
}

void emp_list :: display()
{
 int i;
 for(i = 0; i < n; i++)
 cout << e[i].empno << " " << e[i].name << "\n";
}

char* emp_list :: operator [] (int eno)
{
 int i;
 for(i = 0; i < n; i++)
     if (eno == e[i].empno)
         return e[i].name;
}

int emp_list :: operator [] (char* ename)
{
    int i;
    for(i = 0; i < n; i++)
        if (strcmp(e[i].name, ename) == 0)
            return e[i].empno;
}

int main(void)
{
    emp_list el(5);
    cout << "Enter empno and name of five employees \n";
    el.get();
    el.display();
    int eno;
    eno = el["Nishu"];
    cout << " empno of Nishu = " << eno;
    char *ename;
    ename = el[123];
    cout << " Name of employee with empno 123 " << ename << "\n";
    return 0;
}
```

### Input-Output:

Enter empno and name of five employees
121 Nishu
122 Harsha
123 Raghu
124 Leela
125 Dev
empno of Nishu = 121
Name of employee with empno 123 Raghu

### Explanation

In Program 15.8, the structure emp is defined with the members empno and name of type int and array of char type respectively. The class emp_list is defined with a pointer to emp type e and an integer member n. The constructor in the emp_list class takes an argument m of int type; sets m to the member n; allocates memory for n employees’ details. The member functions get() and display() accept and display the details of n employees. The following two member functions overload the [] operator:

```cpp
char* operator [] (int eno)
{
    int i;
    for(i = 0; i < n; i++)
    if (eno == e[i].empno)
    return e[i].name;
}
```

The above function takes eno of int type as its argument. Within the function a loop is set up to find a matching eno in the list of employees. On finding a match the name of the employee is returned by the function. Note that now a variable of emp_list can now be associated with the [] operator with the value of eno specified within the square brackets and it produces the name of the corresponding employee.

```cpp
int operator [] (char* ename)
{
    int i;
    for(i = 0; i < n; i++)
    if (strcmp(e[i].name, ename) == 0)
    return e[i].empno;
}
```

The above function takes ename, a pointer to char type, as its argument. Within the function a loop is set up to find a matching name in the list of employees. On finding a match the eno of the employee is returned by the function. Note that now a variable of emp_list can now be associated with the [] operator with name of an employee in the list specified within the square brackets and it produces the eno of the corresponding employee.

## 15.7 Overloading Function Call Operator ( )

The function call operator () is rather unusual and infrequently overloaded. The most distinguishing feature of this operator is that it is “unary” operator and it can be applied to multiple arguments. The function call operator is the only operator that can have more than one argument.

Program 15.9 illustrates overloading the operator.

| Program 15.9 To Overload Function Call Operator () |
|---|
| |

```cpp
#include <iostream.h>
#include <iomanip.h>
class matrix
{
    private:
    int a[3][3];

public:
    int& operator () (int, int);
};

int& matrix :: operator () (int i, int j)
{
    return a[i][j];
}

int main(void)
{
    matrix m;
    int i, j;

    cout << "Enter the matrix elements \n";
    for(i = 0; i < 3; i++)
        for(j = 0; j < 3; j++)
            cin >> m(i, j);

    cout << "The matrix m is \n";
    for(i = 0; i < 3; i++)
    {
        for(j = 0; j < 3; j++)
            cout << setw(4) << m(i, j);
        cout << "\n";
    }

    return 0;
}
```

### Input-Output:

Enter the matrix elements 3*3
1 2 3 4 5 6 7 8 9
The matrix m is
1 2 3
4 5 6
7 8 9

### Explanation

In Program 15.9, the class matrix is defined with an array a of two dimensions as its member data. The line of code int& operator () (int, int); within the class is the prototype of the function, which overloads the function call operator (). The function takes arguments of int type and it returns a reference to int type. The purpose of the function is to return a reference to a matrix element identified by the row subscript and the column subscript passed as the arguments. So an expression m(i, j) where m is an object of matrix class turns out to be a reference to the element in the ith row and the jth column of the matrix.

In the main(), m is declared to be an object of matrix type. The elements of the two-dimensional array, the member data of the object m, are accepted and displayed using overloaded function call operator.

## 15.8 Overloading New and Delete Operators

We know that the new and the delete operators enable us to allocate and deallocate memory during runtime of a program. The C++ language further enhances their ability to deal with customized allocation and deallocation thereby enabling us to take full control over memory allocation and deallocation.

### Program 15.10 To Overload New and Delete Operators

```cpp
#include <stdio.h>
#include <iostream.h>
#include <iomanip.h>
#define SIZE 10

class vector
{
 private:
 int *a;

 public:
 void* operator new(size_t);
 void get();
 void display();
 void operator delete(void*);
};

void* vector :: operator new(size_t m)
{
 return new int* [SIZE];
}

void vector :: get()
{
 int i;

 cout << "Enter" << SIZE << "numbers" << "\n";
 for(i = 0; i < SIZE; i++)
 cin >> a[i];
}

void vector :: display()
{
 int i;
 cout << "The numbers are \n";
 for(i = 0; i < SIZE; i++)
 cout << setw(4) << a[i];
}

void vector :: operator delete(void* p)
{
 delete p;
}

int main(void)
{
	vector* v = new vector;
	v->get();
	v->display();
	delete v;
	return 0;
}
```

### Input-Output:

Enter 10 numbers
10 21 23 54 65 78 43 87 56 54
The numbers are
10 21 23 54 65 78 43 87 56 54

### Explanation

In Program 15.10, the class vector is defined with a pointer to int type a as its member data. The line of code void* operator new(size_t); is the prototype for the new operator overloading function. It indicates that the function takes an argument of size_t int type and returns a pointer to void type. The line of code void operator delete(void*); is the prototype of the delete operator overloading function. The function requires a pointer to void type as the argument. Now, we will have a look at the definition of the functions.

```cpp
void* vector :: operator new(size_t m)
{
	return new int*[SIZE];
}
```

The function allocates memory for SIZE values of int type and pointer to it is returned by the function. Because of the presence of the above function as part of the class, the statement vector* v = new vector; causes memory to be allocated for SIZE values of int type. Note that in the absence of the function the statement causes memory for a pointer to an integers only. The delete operator overloading function requires a pointer to void type as its argument and within its body it uses the operator delete with the pointer to deallocate the memory.

## 15.9 Overloading Operators Using Friend Functions

Suppose a is an object of integer class and i is a variable of int type. The statement b = a * i; will be valid statement if the operator * is overloaded in the class. The member function for the purpose would be as follows:

```cpp
integer integer :: operator *(int i)
{
	integer t;
	t.x = x * i;
	return t;
}
```
