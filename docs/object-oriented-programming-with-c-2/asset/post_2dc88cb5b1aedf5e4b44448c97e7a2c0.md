
```cpp
int main(void)
{
    integer a, b(15), c(b);
    cout << "Member data of a = ";
    a.display();
    cout << "Member data of b = ";
    b.display();
    cout << "Member data of c = ";
    c.display();
    return 0;
}
```

### Input-Output:

```
Member data of a = 10
Member data of b = 15
Member data of c = 15
```

### Explanation

In Program 14.7, the objects a, b and c are initialized with the help of default constructor, parameterized constructor and copy constructor respectively. The member data of the object a is displayed to be 10. The member data of both b and c are displayed to be 15. Note that the object c is a duplicate of b.

### Program 14.8 To Illustrate Multiple Constructors

```cpp
#include <iostream.h>
class measure
{
private:
    int feet;
    float inches;
public:
    measure()
    {
        feet = 5;
        inches = 5.25;
    }
    measure(int f, float i)
    {
        feet = f;
        inches = i;
    }
    measure(measure& m)
    {
        feet = m.feet;
        inches = m.inches;
    }
    void display()
    {
        cout << feet << "=" << inches << "\n";
    }
};
int main(void)
{
    measure m1, m2(10, 5.6), m3(m2);
    cout << "m1 = ";
    m1.display();
    cout << "m2 = ";
    m2.display();
    cout << "m3 = ";
    m3.display();
    return 0;
}
```

### Input-Output:

```
m1 = 5-5.25
m2 = 10-5.6
m3 = 10-5.6
```

### Explanation

In Program 14.8, the objects m1, m2 and m3 are initialized with the help of default constructor, parameterized constructor and copy constructor respectively. The member data of the object m1 is displayed to be 5 (feet) and 5.25 (inches). The member data of both m2 and m3 are displayed to be 10 (feet) and 5.6 (inches). Note that the object m3 is a duplicate of m2.

## 14.5 Using a Constructor to Return an Object

A constructor can be employed to return an object from a function without using a temporary object within the function. Let us now understand this with the following programs.

### Program 14.9 To Return an Object Using a Constructor

```cpp
#include <iostream.h>
class integer
{
private:
    int x;
public:
    integer();
    integer(int);
    void get();
    void display();
    integer sum(integer&);
};

integer::integer()
{
    x = 0;
}

integer::integer(int y)
{
    x = y;
}

void integer::get()
{
    cin >> x;
}

void integer::display()
{
    cout << x << "\n";
}

integer integer::sum(integer& b)
{
    x += b.x;
    return integer(x);
}

int main(void)
{
    integer a, b, c;

    cout << "Enter the value of a \n";
    a.get();
    cout << "Enter the value of b \n";
    b.get();
    cout << "The value of a =";
    a.display();
    cout << "The value of b =";
    b.display();

    c = a.sum(b);

    cout << "The sum of a and b = ";
    c.display();

    return 0;
}
```

### Input-Output:

```
Enter the value of a
4
Enter the value of b
8
The value of a = 4
The value of b = 8
The sum of a and b = 12
```

### Explanation

In Program 14.9, the member function sum( ) is to find the sum of two objects of the class integer. After adding the member data of the object, which is passed as the argument, to the member data x in the function, we have used the expression integer(x) as part of the return statement. Here an object is constructed with the member data value x and it is returned to the calling program.

In the main( ), the statement c = a.sum(b) ; invokes the sum( ) member function of the class, in which the sum of a and b is found out. The new object created by the function is collected by the object c.

### Program 14.10 To Return an Object Using a Constructor

```cpp
#include <iostream.h>
class measure
{
private:
    int feet;
    float inches;
public:
    measure();
    measure(int, float);
    void get();
    void display();
    measure sum(measure&);
};
measure::measure()
{
    feet = inches = 0;
}
measure::measure(int f, float i)
{
    feet = f;
    inches = i;
}

void measure::get()
{
    cin >> feet >> inches;
}
void measure::display()
{
    cout << feet << "-" << inches << "\n";
}
measure measure::sum(measure m)
{
    feet += m.feet;
    inches += m.inches;
    if (inches >= 12)
    {
        feet++;
        inches -= 12;
    }
    return measure(feet, inches);
}

int main(void)
{
    measure m1, m2;
    cout << "Enter feet and inches of m1 \n";
    m1.get();
    cout << "Enter feet and inches of m2 \n";
    m2.get();
    measure m3 = m1.sum(m2);
    cout << "Sum =";
    m3.display();
    return 0;
}
```

### Input-Output:

```
Enter feet and inches of m1
4
5
Enter feet and inches of m2
6
5
Sum = 10-10
```

### Explanation

In Program 14.10, the member function sum() is to find the sum of two objects of the class measure. Within the body of the function, the two measurements are added. The sum is collected by the member data of the object with which the function is invoked. We have used the expression measure(feet, inches) as part of the return statement. Here an object is constructed with the member data value feet and inches and it is returned to the calling program.

In the main(), the statement m3 = m1.sum(m2); invokes the sum() member function of the class, in which the sum of m1 and m2 is found out. The new object created by the function is collected by the object m3.

## 14.6 Destructor and its Characteristics

A destructor is defined to be another special member function of a class, which helps in releasing the memory occupied by an object when it goes out of scope.

The following are the characteristics of a destructor:

- It should be a public member.
- The name of the destructor should be as that of the class name and it is preceded by the tilde symbol ~.
- It can not take arguments and does not return any value.
- No return type should be specified including void.
- Delete operator is to be used to deallocate the memory allocated by new operator in the constructors.

### Program 14.11 To Illustrate Destructor

```cpp
#include <iostream.h>

int count = 0;
class integer
{
    private:
        int x;
    public:
        integer(int y)
        {
            count++;
            cout << "\nObject-" << count << " created" << "\n";
            x = y;
        }
        ~integer()
        {
            cout << "\nobject-" << count << " destroyed" << "\n";
            count--;
        }
};

int main(void)
{
    integer a(10), b(20);
    return 0;
}
```

### Input-Output:

```
Object-1 created
Object-2 created
Object-2 destroyed
Object-1 destroyed
```

### Explanation

In Program 14.11, the class integer has a constructor with one argument and it also has destructor. A global variable count with initial value zero is used to assign a number to each object while it is created. Within the constructor the variable is incremented with the statement count++.

### Program 14.12 To Illustrate Destructor

```cpp
#include <iostream.h>
class vector
{
    private:
    int *a;
    int n;
    public:
    vector(int m)
    {
    n = m;
    a = new int[n];
    }
    void display()
    {
    int i;
    for(i = 0; i < n; i++)
    cout << a[i] << "\n";
    }
    void accept()
    {
    int i;
    for(i = 0; i < n; i++)
    cin >> a[i];
    }
    ~vector()
    {
    delete a;
    }
};
int main(void)
{
    vector v(5);
    cout << "Enter 5 values \n";
    v.accept();
    cout << "The values of v are \n";
    v.display();
    return 0;
}
```

### Input-Output:

```
Enter 5 values
3 4 6 8 9
The values of v are
3
4
6
8
9
```

### Explanation

In Program 14.12, the class vector has a pointer to int type a, and an int member n as its member data. An object of vector type can represent an array of int type. The class vector employs a dynamic constructor with an argument m of int type as its argument. Within the function the argument m is assigned to the member n and it allocates memory for the array of n elements in the memory heap. Once the dynamic array is allocated, the address of the first element in the array is assigned to the pointer a. The dynamically allocated memory for the vector is not released even after the vector goes out of scope. Only the memory allocated for a and n are released (they are allocated memory in the stack). Whereas the memory occupied by the dynamic array remains intact. It is released explicitly with the help of the destructor.

```cpp
~vector()
{
    delete a;
}
```

## 14.7 Recursive Constructor

We know that a recursive function is one which calls itself. Just as we make free functions and normal member functions in classes call themselves, we can even make a constructor also call itself. Program 14.13 illustrates a constructor calling itself.

### Program 14.13 To Illustrate Recursive Constructor

```cpp
#include <iostream.h>
#include <conio.h>
#include <process.h>

class fact
{
    int f;
public:
    fact()
    {
        f = 1;
    }
```
