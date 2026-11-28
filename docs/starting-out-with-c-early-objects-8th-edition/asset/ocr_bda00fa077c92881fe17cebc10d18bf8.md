```
struct Employee
{
    string name;       // Employee name
    int vacationDays,  // Vacation days allowed per year
        daysUsed;      // Vacation days used so far

    Employee(string n = "", int d = 0)  // Constructor
    {  name = n;
       vacationDays = 10;
       daysUsed = d;
    }
};
```

# Nested Structures

Just as objects of one class can be nested within another class, instances of one structure can be nested within another structure. For example, consider the following declarations:

```
struct Costs
{
    double wholesale;
    double retail;
};

struct Item
{
    string partNum;
    string description;
    Costs pricing;
};
```

The costs structure has two double members, wholesale and retail. The Item structure has three members. The first two, partNum and description, are string objects. The third, pricing, is a nested Costs structure. If widget is defined to be an Item structure, Figure 7-8 illustrates its members.

# Figure 7-8

![](bbox=[0.27, 0.68, 0.72, 0.83])

They would be accessed as follows:

```
widget.partnum = "123A";
widget.description = "iron widget";
widget.pricing.wholesale = 100.0;
widget.pricing.retail = 150.0;
```