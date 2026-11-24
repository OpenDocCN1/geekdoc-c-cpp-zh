```
printf("Name:%s\nbirthdate:%s\nguardian:%s\n",
 emp[i].name, emp[i].birthdate, emp[i].u.husband);
 }
}
```

```
Result of program
Name:SITA
birthdate:19/11/1958
guardian:RAM
```

The employee details are given in the form of struct emp which also contains union for guardian. All the string variables have been given as pointers to char. The struct is defined as an array of size 2, and the initial values of emp[0] and emp[1] are assigned for each member. Next the data of employees whose basic equals 12000 are printed. Note how the union is handled. You will note that in such cases when only one of the three will be entered, there is no need to reserve memory for storing 3 variables. It is enough to store only one of them. Union provides a methodology for achieving this.

# ENUMERATED DATA TYPES

Remember we have been postponing discussion of this basic data type. We will discuss it now. The keyword for this data type is enum. We can define guardian as follows:

```
enum guardian
{
    father,
    husband,
    guardian
};
```

Note that there are no semicolons, but only a comma after the members except the last member. There is not even a comma after the last member. There is no conflict between both guardians. The top one is enum and the bottom one is a member of enum guardian. See the similarity between structure, union and enum. That is the reason the discussions on enum has been postponed. The enum variables can be declared as follows:

```
enum guardian, emp1, emp2, emp3;
```

This is similar to structures and unions. The first part is the declaration of the data type. The second part is the declaration of the variable.

The initial values can be assigned in a simpler manner as given below:

```
emp1 = husband;
emp2 = guardian;
emp3 = father;
```

We have to assign only those declared as part of the enum declaration. Assigning constants not declared will cause error. The compiler treats the enumerators given within the braces as constants. The first enumerator father will be treated as 0, the husband as 1 and the guardian as 2. Therefore it is strictly as per the natural order starting from 0.