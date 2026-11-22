# EXPLANATION : The function

```
void operator + (demo_sum temp)
{
    int x;
    x= num + temp.num;
    cout << "sum of two is " << x << endl;
}
```

Overloads binary + and accepts an argument of class demo_sum type. In the main the statement d1+d2; is interpreted internally as d1.operator + (d2) i.e. d1 calls the function d1 and pass d2 as argument to this overloaded binary + operator function. Inside the function num belongs to objects d1 (The members of the objects who calls the function can be inside the function without using object name with dot operator, other syntax using this pointer will be discussed later on) and d2 is copied to temp object so temp.num is a copy of d2.num. The function finds the sum and displays it.

```
/*PROG 8.3 OVERLOADING BINARY + WITH CLASS OBJECTS AS ARGUMENT VER 2*/
#include <iostream.h>
#include <conio.h>
class demo_sum
{
    private :
        int num;
        static int count;
    public :
        void input( )
        {
            cout << "Enter the number for object" << c << + count << "\n";
            cin >> num;
        }
    int operator + (demo_sum temp)
    {
        return(num + temp.num);
    }
    void show( )
    {
        cout << "The num is " << num << endl;
    }
};
int demo_sum :: count;
```