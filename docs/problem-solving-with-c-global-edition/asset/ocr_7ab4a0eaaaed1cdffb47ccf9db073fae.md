A member variable of type string that contains the company area of responsibility (such as Production, Accounting, or Personnel).
A member variable of type string that contains the name of this administrator's immediate supervisor.
A protected: member variable of type double that holds the administrator's annual salary. It is possible for you to use the existing salary member if you did the change recommended earlier.
A member function called set_supervisor, which changes the supervisor name.
A member function for reading in an administrator's data from the keyboard.
A member function called print, which outputs the object's data to the screen.
An overloading of the member function print_check() with appropriate notations on the check.

+   2. Create a class Animal with private member variables for color, gestation type, and feeding type. The Animal should walk and speak by giving a text output of how the animal does that. Add birds and mammals to the hierarchy. Test all member functions.

+   3. Listed below are definitions of two classes that use inheritance, code for their implementation, and a main function. Put the code into appropriate files with the necessary include statements and preprocessor statements so that the program compiles and runs. It should output “Circle has radius 2 and area 12.5664”.

```
class Shape
{
public:
    Shape();
    Shape(string name);
    string getName();
    void setName(string newName);
    virtual double getArea() = 0;

private:
    string name;
};

Shape::Shape()
{
    name = "";
}

Shape::Shape(string name)
{
    this->name = name;
```

![](bbox=[0.07, 0.52, 0.18, 0.6])