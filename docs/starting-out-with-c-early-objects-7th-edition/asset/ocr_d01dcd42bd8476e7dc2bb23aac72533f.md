```
return basePay;
}
/**************************************************************
* *
* This function uses the getOvertimePay
* function to compute and return an employee's overtime pay.
* *
**************************************************************/
double getOvertimePay(double hoursWorked)
{
    double overtimePay;
    if (hoursWorked > BASE_HOURS)
    {
        overtimePay = (hoursWorked - BASE_HOURS) * PAY_RATE * OT_MULTIPLIER;
    }
    else
    {
        overtimePay = 0.0;
    }
    return overtimePay;
}
```

```
Program Output with Example Input Shown in Bold
How many hours did you work? 40[Enter]
Hourly pay rate? 10[Enter]
Overtime pay $ 276.60
Total pay $ 676.60
```

Let's take a closer look at the program. Three global constants are defined in lines 7, 8, and 9. The PAY_RATE constant is set to the employee's hourly pay rate, which is 22.65. The max_hours constant is set to 40.0, which is the number of hours an employee can work in a week without being paid overtime. The OT_MULTIPLIER constant is set to 1.5, which is the pay rate multiplier for overtime hours. This means that the employee's hourly pay rate is multiplied by 1.5 for all overtime hours.

Because these constants are global, and are defined before all of the functions in the program, all the functions may access them. For example, the getBasePay function accesses the BASE_HOURS constant in lines 53 and 54, and accesses the PAY_RATE constant in lines 54 and 56. The getOvertimePay function accesses the BASE_HOURS