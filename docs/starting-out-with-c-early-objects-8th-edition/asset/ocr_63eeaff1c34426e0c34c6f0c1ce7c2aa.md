In Program 7-13 the variable employee is defined in line 17 to be an instance of a Payroll structure. Its five data members can then be accessed with the dot operator through the name of the variable. For example, in line 22 the following statement reads a value into the variable's empNumber member.

```
cin >> employee.empNumber;       // Correct
```

It would have been wrong to try to access this member through the name of the structure type.

```
cin >> Payroll.empNumber;       // Wrong!
```

# Displaying and Comparing Structure Variables

In Program 7-13 each member of the employee structure variable was displayed separately. This is necessary because the entire contents of a structure variable cannot be displayed by simply passing the whole variable to cout. For example, the following statement will not work.

```
cout << employee << endl;       // Error!
```

Likewise, while it is possible to compare the contents of two individual structure members, you cannot perform comparison operations on entire structures. For example, if employee1 and employee2 are both Payroll structure variables, this comparison will cause an error.

```
if (employee1 == employee2)       // Error!
```

The following comparison, on the other hand, is perfectly legal.

```
if (employee1.hours == employee2.hours) // Legal
```

# Initializing a Structure

There are two ways a structure variable can be initialized when it is defined: with an initialization list or with a constructor.

The simplest way to initialize the members of a structure variable is to use an initialization list. An initialization list is a list of values used to initialize a set of memory locations. The items in the list are separated by commas and surrounded by braces. Suppose, for example, the following Date structure has been declared:

```
struct Date
{ int day,
    month,
    year;
};
```

A Date variable can now be defined and initialized by following the variable name with the assignment operator and an initialization list, as shown here:

```
Date birthday = {23, 8, 1983};
```

This statement defines birthday to be a variable which is a Date structure. The values inside the curly braces are assigned to its members in order. So the data members of birthday have been initialized as shown in Figure 7-7.