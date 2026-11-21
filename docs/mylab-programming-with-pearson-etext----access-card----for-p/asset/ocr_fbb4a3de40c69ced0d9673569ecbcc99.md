# DISPLAY 15.8 Using Derived Classes (part 2 of 2)

```
cout << "Check for " << joe.get_name()
<< " for " << joe.get_hours() << " hours.\n";
joe.print_check();
cout << endl;

SalariedEmployee boss("Mr. Big Shot", "987-65-4321", 10500.50);
cout << "Check for " << boss.get_name() << endl;
boss.print_check();

return 0;
}
```

The functions set_name, set_ssn, set_rate, set_hours, and get_name are inherited unchanged from the class Employee. The function get_hours is redefined. The function get_hours was added to the derived class HourlyEmployee.

# Sample Dialogue

```
Check for Mighty Joe for 40 hours.
--------------------------------------
Pay to the order of Mighty Joe
The sum of 820 Dollars
--------------------------------------
Check Stub: NOT NEGOTIABLE
Employee Number: 123-45-6789
Hourly Employee.
Hours worked: 40 Rate: 20.5 Pay: 820
--------------------------------------
Check for Mr. Big Shot
--------------------------------------
Pay to the order of Mr. Big Shot
The sum of 10500.5 Dollars
--------------------------------------
Check Stub NOT NEGOTIABLE
Employee Number: 987-65-4321
Salaried Employee. Regular Pay: 10500.5
--------------------------------------
```

# Redefining Versus Overloading

Do not confuse redefining a function definition in a derived class with overloading a function name. When you redefine a function definition, the new function definition given in the derived class has the same number and