address. A pointer is simply a variable that holds an address in memory. Let's take a look at how we can use pointers in a program.

```
#include <iostream>
#include <string>

class A
{
public:
    A();
    A(int i_data, float f_data);
    void F(std::string message);
    void SetIntData(int i_data) { int_data = i_data; }
    void SetFloatData(int f_data) { float_data = f_data; }
    void PrintData();

private:
    int int_data;
    float float_data;
};

int main()
{
    std::cout << "Creating an A object:\n\n";
    A a;
    a.SetIntData(9);
    a.SetFloatData(2.18);
    a.PrintData();

    std::cout << "\n\nCreating a pointer to an A object:\n\n";
    A* A_ptr = &a;
    std::cout << "Calling F from the pointer:\n";
    (*A_ptr).F("Call F.");

    std::cout << "\nCalling methods using arrow notation:\n\n";
    A_ptr->SetIntData(3);
    A_ptr->SetFloatData(4.99f);
    A_ptr->PrintData();
}
```