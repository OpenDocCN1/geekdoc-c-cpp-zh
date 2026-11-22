
```
Input-Output:
m1 = 3, 4.5
m2 = 8, 5.7
```

### Explanation

In Program 14.4, because of the presence of the constructor with two arguments in the class measure, we could declare object of the class with initial values. In response to the declaration `measure m1(3, 4.5), m2(8, 5.7);` the feet member data of m1 is assigned 3 and the inches member data of the object is assigned 4.5. Similarly, the feet member data of m2 is assigned 8 and the inches member data of the object is assigned 5.7.

Here also, the arguments in the constructor can have default values. Constructor with default values for its arguments is as follows:

```
measure(int f = 0, float i = 0)
{
    feet = f;
    inches = i;
}
```

In this case, we can declare objects with or without initial values.
`measure m1;` Here, both feet and inches of m1 would be 0, the default value.
`measure m2(4, 7.8);` Here, feet and inches of m2 are assigned 4 and 7.8 respectively.

## 14.3.3 Copy Constructor

Many a time, we require to create objects which are duplicates of other objects already available. This is done with the help of special constructor called copy constructor.

A copy constructor in class B takes the following form:

```
B(B& b)
{
    Statements;
}
```

The constructor takes a reference to the class type and the values of the members of the referenced object are assigned to the members of the class.

A constructor which initializes an object with another object is called the copy constructor.

### Copy constructor in Integer class:

```
integer(integer& b)
{
    x = b.x;
}
```

### Copy constructor in measure class:

```
measure(measure& m)
{
    feet = m.feet;
    inches = m.inches;
}
```

## 14.3.4 Dynamic Constructor

Sometimes we may require to dynamically allocate memory for objects of classes during their creation. This is done with the help of dynamic constructors. The dynamic constructors use the new operator to allocate memory for objects during runtime. A constructor which allocates memory and initializes an object during runtime is called a dynamic constructor.

Consider the following example:

```
class vector
{
    private:
        int *a;
    public:
        vector(int n)
        {
            a = new int[n];
        }
};
```

Here, the member data a of the class vector is a pointer to int type. The constructor takes an argument n of int type and allocates memory for n integers. The address of the first element in the dynamic array is assigned to the pointer a.

## Program 14.5 To Illustrate Dynamic Constructor

```
#include <iostream.h>
#include <string.h>

class string
{
    private:
        char *str;
        int length;
    public:
        string()
        {
            length = 0;
            str = new char[length + 1];
            strcpy(str,"");
        }

        string(char *cp)
        {
            length = strlen(cp);
            str = new char[length + 1];
            strcpy(str, cp);
        }

        void display()
        {
            cout << str << "\n";
        }
};
int main(void)
{
    string s1, s2("Welcome");
    s1.display();
    s2.display();
    return 0;
}
```

Input-Output:
Welcome

### Explanation

In Program 14.5, the class string is defined with the member data str, a pointer to char type and length, which is of int type. An object of string type would thus collect a string and its length in the members str and length respectively. The class has two dynamic constructors:

Consider the constructor

```
string()
{
    length = 0;
    str = new char[length + 1];
    strcpy(str, "");
}
```

The statement `str = new char[length + 1];` allocates memory for a character (one byte) and assigns the address of the location to the pointer str, and the statement `strcpy(str, "");` copies the empty string (only null character) to str. This constructor gets invoked when we declare an object of string type without any value.

Consider the following constructor:

```
string(char *cp)
{
    length = strlen(cp);
    str = new char[length + 1];
    strcpy(str, cp);
}
```

Here, the constructor takes cp, a pointer to char type, as its argument. Within the function, the length of the string passed to it is found using the statement `length = strlen(cp);`. Now, the function knows how much memory space to allocate and it allocates the required amount of memory space using the statement `str = new char[length + 1];`. Once the required amount of memory for the string is allocated, the string is copied to the block pointed to by str. This constructor gets invoked when we declare an object of string type with a string as an initial value.

Note that in both the constructors length + 1 bytes allocated since one extra byte is for the null character `'\0'`.

Let us write one more program to understand dynamic constructor better. Here we construct objects with two-dimensional array as their member data. We know that a two-dimensional array is an array of one-dimensional arrays and we also know that a pointer to the first element of the array denotes the one-dimensional array. Consider the following declaration `int b[10];` Here b represents the array and it is a pointer to the first element in the array. Having said that a two-dimensional array is an array of one-dimensional arrays, to allocate memory dynamically we need to first allocate memory for the pointers to the required number of one-dimensional arrays (rows). The variable, which collects the starting address of the block thus, allocated should be a pointer to pointer to the given type. Hence the member data of the class matrix defined below consists of a pointer to pointer to int type.

## Program 14.6 To Illustrate Dynamic Constructor

```
#include <iostream.h>
#include <iomanip.h>

class matrix
{
private:
    int **a;
    int r, c;
public:
    matrix()
    {
    }
    matrix(int r1, int c1)
    {
        int i;
        r = r1;
        c = c1;
        a = new int*[r];
        for(i = 0; i < r; i++)
            a[i] = new int[c];
    }
    void read()
    {
        int i, j;
        for(i = 0; i < r; i++)
            for(j = 0; j < c; j++)
                cin >> a[i][j];
    }
    void display()
    {
        int i, j;
        for(i = 0; i < r; i++)
        {
            for(j = 0; j < c; j++)
            {
                cout << setw(4) << a[i][j];
                cout << "\n";
            }
        }
    }
};

int main(void)
{
    matrix m;
    int rows, cols;
    cout << "Enter rows and cols \n";
    cin >> rows >> cols;
    m = matrix(rows, cols);
    m.read();
    m.display();
    return 0;
}
```

## Input-Output:

```
Enter rows and cols
3 4
Enter the elements of the matrix
1 2 3 4 5 6 7 8 9 5 7
1 2 3 4
5 6 7 8
9 3 5 7
```

### Explanation

In Program 14.6, the class matrix is defined with a pointer to pointer to int type a and two plain int members r and c. The member a represents the two-dimensional array being created and r and c represent the number of rows and the number of columns respectively. The class consists of two overloaded constructors. One of them does not take any arguments and even the body of the function is empty. This is required to declare objects of the class without arguments. The second constructor forms the core part of the program since it is in this function memory for the matrix is allocated dynamically. It takes two arguments r1 and c1, which are to set the member data r and c of the class. The statement `a = new int *[r];` when executed allocates contiguous space for r pointers to int type and the starting address of the block is assigned to a.
Suppose r = 5, memory gets allocated as follows:

| | | | ......... | |
|---|---|---|---|---|
| a[0] | a[1] | a[2] | a[3] | a[4] |

Here note that each a[i] is a pointer to int type and thus can represent a one-dimensional array. Now consider the segment,

```
for(i = 0; i < r; i++)
    a[i] = new int[c];
```

Here, when i takes 0, memory for the first one-dimensional array with c elements (first row) is allocated. Similarly when i takes 1, memory for the second one-dimensional array with c elements gets allocated and so on. When the loop completes, memory for the entire two-dimensional array is made available with a[i][j] representing the location in the ith row and jth column.

The member functions read() and display() do the job of accepting and displaying the matrix elements.

In the main(), the values of rows and columns are accepted and they are dynamically set to the member data r and c of the object m with the statement `m = matrix(rows, cols);` Note that the constructor is called explicitly. After the execution of the constructor, the two-dimensional array with the given number of rows and columns has been created. The statements `m.read();` and `m.display();` accept and display the matrix elements respectively.

## 14.4 Multiple Constructors in a Class

A class can have more than one constructor. When used, a proper constructor will be invoked depending on the signature of the constructor. Programs 14.7 and 14.8 illustrate the inclusion of default constructor, parameterized constructor and copy constructor in a single class.

## Program 14.7 To Illustrate Multiple Constructors

```
#include <iostream.h>

class integer
{
 private:
    int x;

 public:
    integer()
    {
        x = 10;
    }
    integer(int y)
    {
        x = y;
    }
    integer(integer& b)
    {
        x = b.x;
    }
    void display()
    {
        cout << x << "\n";
    }
};
```
