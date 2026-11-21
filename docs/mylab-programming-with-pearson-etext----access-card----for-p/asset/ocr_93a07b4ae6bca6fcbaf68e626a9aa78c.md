It is also possible to make a member function private. Like a private member variable, a private member function can be used in the definition of any other member function, but nowhere else, such as in the main part of a program that uses the class type. For example, the member function DayOfYear::check_date in Display 10.4 is a private member function. The normal practice is to make a member function private if you only expect to use that member function as a helping function in the definitions of the member functions.

The keyword public is used to indicate public members the same way that the keyword private is used to indicate private members. For example, for the class DayOfYear defined in Display 10.4, all the member functions except DayOfYear::check_date are public members (and all the member variables are private members). A public member can be used in the main body of your program or in the definition of any function, even a nonmember function.

You can have any number of occurrences of public and private in a class definition. Every time you insert the label

public:

the list of members changes from private to public. Every time you insert the label

private:

the list of members changes back to being private members. For example, the member function do_something_else and the member variable more_stuff in the following structure definition are private members, while the other four members are all public:

```
class SampleClass
{
public:
    void do_something();
    int stuff;
private:
    void do_something_else();
    char more_stuff;
public:
    double do_yet_another_thing();
    double even_more_stuff;
};
```

If you list members at the start of your class definition and do not insert either public: or private: before these first members, then they will be private members. However, it is a good idea to always explicitly label each group of members as either public or private.

![](bbox=[0.78, 0.32, 0.85, 0.38])