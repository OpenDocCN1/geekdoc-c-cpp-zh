```
else
    deductDentalInsurance = 0;
if (code >= 2)
{
    deductMedicalInsurance = 1;
    code -= 2;
}
else
    deductMedicalInsurance = 0;
if (code >= 1)
{
    isFullTime = 1;
    code -= 1;
}
else
    isFullTime = 0;
}
```

Figure 14-18 (continued)

> **TIP** To avoid the long string of comparison operations in the `convertIntToBits()` function, you could create the following version of the function:
> 
> ```cpp
> void Employee::convertIntToBits(unsigned code)
> {
>     int *p;
>     int *p;
>     p = &dental;
>     *p = code;
> }
> ```
> 
> In this version, a pointer is set to the address of `dental`. Then the pointer is incremented so it holds the address of the first bit of the integer because bits contain the `Employee` codes. The value of the integer at this address, which is the start of the list of bit fields, is assigned the code argument.

The main() function in Figure 14-19 establishes a NEW_BENEFIT_MASK with a value of 66. The value is set to 66 because an integer with the deductRetirementPlan and deductMedicalInsurance bits turned on has 18 in the columns valued at 64 and 2. The program creates an array of Employee objects and assigns values to each Employee's fields. The second for loop within the program is used to display each Employee's field values.