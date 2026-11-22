```
class Employee
{
  private:
    int idNum;
    unsigned isFullTime:1;
    unsigned deductMedicalInsurance:1;
    unsigned deductDentalInsurance:1;
    unsigned deductLifeInsurance:1;
    unsigned deductUnionDues:1;
    unsigned deductSavingsBonds:1;
    unsigned deductRetirementPlan:1;
    unsigned deductCharitableContribution:1;
};
```

Figure 14-6 Partial Employee class definition

When you store 0s and 1s in the bit fields for an object, you can think of them as individual fields or as a single unit. For example, Figure 14-7 shows how an Employee who is not full-time and who elects the dental insurance, life insurance, and savings bond options, but no others, appears in computer memory. With 1s representing yes and 0s representing no, the Employee's eight separate flags form the binary number 00101100. (The flag 0 represents the first field listed within the class—isFullTime.) If you treat this group of flags as a binary number and assign the binary numbering system column values to each column, then the Employee's deduction group value is 32 + 8 + 4, or 44 in the decimal system.

![](bbox=[0.02, 0.57, 0.65, 0.82])

Figure 14-7 Representation of Employee with three selected attributes

Suppose you need to select Employees who have elected the three options—life insurance, dental insurance, and savings bonds—for some purpose; perhaps you are going to offer a discounted