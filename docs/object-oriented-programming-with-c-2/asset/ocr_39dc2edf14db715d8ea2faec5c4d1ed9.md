```
{
    integer t;
    if (i.n == 0)
        throw integer();
    t.n = n / i.n;
    return t;
}
void display()
{
    cout << n << "\n";
}
};
```

```
int main(void)
{
    integer a(10), b(0), c;
    try
    {
        c = a / b;
        c.display();
    }
    catch (integer i)
    {
        cout << "Caught integer exception\n";
    }
    return 0;
}
```

# Input-Output:

Caught integer exception

# Explanation

In Program 20.8, the class integer is defined with a private member data n of int type. It also has, in the public section, a default constructor, a constructor with an argument, special member function to overload / operator and a function name display() to display the member data of an object. The core part of the program is the overloading function, which is reproduced below:

```
integer operator /(integer i)
{
    integer t;
    if (i.n == 0)
        throw integer();
    t.n = n / i.n;
    return t;
}
```