# USING THE BITWISE AND OPERATOR WITH A MASK

Comparing an object's bit fields to a decimal value is efficient when you want to find objects with a specific stored pattern. However, the job becomes more difficult when you want to select objects with multiple possible patterns. Suppose, for example, that you want to find all Employees who carry any type of insurance—medical, dental, or life. The bit values for an Employee with these three deductions and no others are shown in Figure 14-11. Such an Employee has combined bit values that equal the decimal number 14. However, if you want to find all Employees who take deductions for any type of insurance, you cannot just compare the Employee's code value to 14. Many other Employee combinations also contain "on" bits for at least one of the three insurance types, but contain other bits as well. For example, an Employee who is full-time and takes deductions for all three insurance types, but takes no other deductions, is represented by 00001111, or 15. Another Employee who is not full-time, but takes every possible deduction, including all three insurance deductions, is represented by 11111110, or 254. Additionally, some Employees take the medical insurance option, but not the dental or life insurance. Others take the life insurance only, and so on. There are many numeric combinations for which at least one of the three insurance fields is 1, and it would take many if statements to compare an Employee with every possible valid combination that includes at least one of the three insurance fields.

```
isFullTime
deductMedicalInsurance
deductDentalInsurance
deductLifeInsurance
deductUnionDues
deductSavingBonds
deductRetirementBonds
deductCharitableContribution
0 0 0 0 1 1 1 0
128 64 32 16 8 4 2 1
8 + 4 + 2 = 14
```

Figure 14-11 Representation of Employee with three kinds of insurance, but no other deductions

C++ provides you with a special set of operators called bitwise operators that you can use in situations like the one just described. Bitwise operators let you manipulate individual bits of integer or character values. One such operator is the bitwise AND operator, which is written as a single ampersand (&). You have already used the logical AND operator (sometimes just called the AND operator without the adjective logical) by placing two ampersands between two Boolean expressions. For example, the following C++ statement displays a

> You first used the logical AND operator in Chapter 3.