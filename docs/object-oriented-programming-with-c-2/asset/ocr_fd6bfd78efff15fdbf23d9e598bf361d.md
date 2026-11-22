The purpose of the function is divide one object of integer type by another object of the same type and to return an object of integer type containing the integral part of the quotient to the calling program. Within the body of the function, the member data of the argument object I (divider) is checked against zero. If it matches with zero, an exception of type integer type is thrown. Otherwise the object containing the quotient after the division of the invoking object (dividend) by the argument object is returned.

In the main(), a, b and c are declared to be objects of type integer type. The objects a and b are defined with the values 10 and 0 respectively. Since the statement c = a / b gives raise to integer exception, it is embedded within try block; as expected, the thrown integer exception is caught by the catch block and displays the message “caught integer exception”.

# 20.9 Exception Handling and Inheritance

We can anticipate exceptions to arise while we make one class inherit from another class. The following program illustrates this.

```
Program 20.9 To Illustrate Exception Handling and Inheritance

#include <iostream.h>
class author
{
    protected:
        char name[20];
};
class book : public author
{
    private:
        char title[20];
        int pages;
    public:
        void get()
        {
            cout << "Enter author name \n";
            cin >> name;
            cout << "Enter Title \n";
            cin >> title;
            cout << "Enter number of pages \n";
            cin >> pages;
            if (pages <= 0)
                throw book ();
        }
}
```