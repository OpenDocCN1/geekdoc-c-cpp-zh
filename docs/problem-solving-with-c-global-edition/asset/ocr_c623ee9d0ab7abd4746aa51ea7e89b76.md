# DISPLAY 15.4 Interface for the Derived Class HourlyEmployee (part 2 of 2)

```
20     void print_check( );
21     private:
22         double wage_rate;
23         double hours;
24     };
25 } //employeeessavitch
26
26 #endif //HOURLY EMPLOYEE_H
```

You only list the declaration of an inherited member function if you want to change the definition of the function.

# DISPLAY 15.5 Interface for the Derived Class SalariedEmployee

```
//This is the header file salariedemployee.h.
//This is the interface for the class SalariedEmployee.
#ifndef SALARIEDEMPLOYEE_H
#define SALARIEDEMPLOYEE_H

#include <string>
#include "employee.h"

using namespace std;

namespace employeessavitch
{
    class SalariedEmployee : public Employee
    {
    public:
        SalariedEmployee( );
        SalariedEmployee (string the_name, string the_ssn,
                          double the_weekly_salary);
        double get_salary( ) const;
        void set_salary(double new_salary);
        void print_check( );
    private:
        double salary; //weekly
    };
} //employeessavitch
#endif //SALARIEDEMPLOYEE_H
```