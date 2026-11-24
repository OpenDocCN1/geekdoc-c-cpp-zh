```
struct MachineRec
{
    int             idNumber;
    string          description;
    float           failRate;
    int             lastServicedMonth;  // Assume 1..12
    int             lastServicedDay;    // Assume 1..31
    int             lastServicedYear;   // Assume 1900..2050
    int             downDays;
    int             purchaseDateMonth;  // Assume 1..12
    int             purchaseDateDay;    // Assume 1..31
    int             purchaseDateYear;   // Assume 1900..2050
    float           cost;
};
```

The MachineRec type has 11 members. There is so much detailed information here that it is difficult to quickly get a feeling for what the record represents. Let's see if we can reorganize it into a hierarchical structure that makes more sense. We can divide the information into two groups: information that changes and information that does not. There are also two dates to be kept: date of purchase and date of last service. These observations suggest use of a record describing a date, a record describing the statistical data, and an overall record containing the other two as components. The following type declarations reflect this structure.

```
struct Date
{
    int month;    // Assume 1..12
    int day;      // Assume 1..31
    int year;     // Assume 1900..2050
};
```

```
struct Statistics
{
    float failRate;
    Date  lastServiced;
    int   downDays;
};
```

```
struct MachineRec
{
    int             idNumber;
    string          description;
    Statistics      history;
    Date            purchaseDate;
    float           cost;
};
```

```
MachineRec machine;
```

The contents of a machine record are now much more obvious. Two of the components of the struct type MachineRec are themselves structs: purchaseDate is of struct type Date, and history is of struct type Statistics. One of the components of struct type Statistics is, in turn, a struct of type Date.