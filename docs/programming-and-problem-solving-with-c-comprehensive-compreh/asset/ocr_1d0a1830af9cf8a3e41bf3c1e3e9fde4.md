record containing the other two as components. The following type declarations reflect this structure.

```
struct Date
{
    int month; // Assume 1..12
    int day; // Assume 1..31
    int year; // Assume 1900..2050
};
struct Statistics
{
    float failRate;
    float lastServiced;
    int downDays;
};
struct MachineRec
{
    int idNumber;
    string description;
    Statistics history;
    Date purchaseDate;
    float cost;
};
MachineRec machine;
```

The contents of a **machine** record are now much more obvious. Two of the components of the **struct** type **MachineRec** are themselves **structs**: **purchaseDate** is of **struct** type **Date**, and **history** is of **struct** type **Statistics**. One of the components of **struct** type **Statistics** is, in turn, a **struct** of type **Date**.

![](bbox=[0.162, 0.582, 0.862, 0.842])

# FIGURE 10.6 Hierarchical Records in machine Variable