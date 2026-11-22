function is made a const member function, any attempt within the function to change the member data of the class gives rise to a compile time error.

# Program 13.17 To Illustrate const Member Function

```
#include <iostream.h>

class emp
{
    private:
        int empno;
        char name[20];
        float salary;
    public:
        void get();
        void display() const;
};

void emp:: get()
{
    cin >> empno >> name >> salary;
}

void emp :: display() const
{
    cout << empno << name << salary;
}

int main(void)
{
    emp e;
    e.get();
    e.display();
    return 0;
}
```

Input-Output:
125 Kishan 25000

# Explanation

In Program 13.17, the class emp is defined with three member data empno, name and salary of type int, array of char and float respectively. Any object of emp type would thus store empno, name and the salary of an employee. The member functions get() and display() are to accept and display the details of an employee respectively. Since the purpose of the member function display() is only to display the details of an employee, it is declared as a constant member function by appending the prototype and the header of the function by the keyword const. Note that the member function get() can not be declared as a constant member function. If it is made then we can not accept the values of the member data of an object.