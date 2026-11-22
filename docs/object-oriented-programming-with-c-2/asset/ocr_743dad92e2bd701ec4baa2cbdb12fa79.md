```
for(int i = 0; i < 2; i++)
{
    cout.width(10);
    cout.setf(ios::left);
    cout << e[i].empno;
    cout.width(10);
    cout.setf(ios::left);
    cout << e[i].name;
    cout.width(10);
    cout.setf(ios::right);
    cout.precision(2);
    cout.setf(ios::fixed);
    cout.setf(ios::showpoint);
    cout << e[i].salary << "\n";
}
return 0;
}
```

# Input-Output:

# List of Employees

| Emno | Name | Salary |
|---|---|---|
| 121 | Nishu | 32300.00 |
| 122 | Prashanth | 9450.98 |
| 123 | Shyam | 14500.76 |

# Explanation

In Program 17.3, empro is left justified within the specified space of 10 columns. name is also left justified within the specified space of 10 columns. salary is right justified within the specified space of 10 columns and it is displayed in fixed notation with the number of digits after the decimal point specified as two and also the display of the decimal point is made mandatory even if it is not required with the help of the flag ios::showpoint. Note that salary of the employee Nishu is 32300.00 if the flag is not used, the salary would be displayed as 32300.

# 17.4.2 Manipulators

Manipulators offer much easier formatting facility. They provide all the features supported by the ios class functions but with increased degree of convenience. Unlike the ios class functions, the manipulators can be directly inserted into the stream. For this reason, the manipulators are preferred over the ios class functions especially while displaying columnar data.

The syntax of the usage of the manipulators is as follows:

```
cout << manipulator << data;
```

We can even have more than one manipulator to format a data item with the following general form:

```
cout << manipulator1 << manipulator2 << < data;
```