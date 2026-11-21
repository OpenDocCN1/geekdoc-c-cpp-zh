# DISPLAY 15.7 Implementation for the Derived Class SalariedEmployee (part 2 of 2)

```
void SalariedEmployee::print_check( )
{
    set_net_pay(salary);
    cout << "\n";
    cout << "Pay to the order of " << get_name( ) << endl;
    cout << "The sum of " << get_net_pay( ) << " Dollars\n";
    cout << "-----------------------------------\n";
    cout << "Check Stub NOT NEGOTIABLE \n";
}
void SalariedEmployee::print_check( )
{
    set_net_pay(salary);
    cout << "\n";
    cout << "Pay to the order of " << get_name( ) << endl;
    cout << "The sum of " << get_net_pay( ) << " Dollars\n";
    cout << "-----------------------------------\n";
    cout << "Check Stub NOT NEGOTIABLE \n";
    cout << "Employee Number: " << get_ssn( ) << endl;
    cout << "Salaried Employee. Regular Pay: "
         << salary << endl;
}
//employeeessavitch
```

Display 15.8 gives a demonstration program that illustrates the use of the derived classes HourlyEmployee and SalariedEmployee.

# DISPLAY 15.8 Using Derived Classes (part 1 of 2)

```
#include <iostream>
#include "hourlyemployee.h"
#include "salariedemployee.h"
using std::cout;
using std::endl;
using namespace employeessavitch;

int main( )
{
    HourlyEmployee joe;
    joe.set_name("Mighty Joe");
    joe.set_ssn("123-45-6789");
    joe.set_rate(20.50);
    joe.set_hours(40);
```