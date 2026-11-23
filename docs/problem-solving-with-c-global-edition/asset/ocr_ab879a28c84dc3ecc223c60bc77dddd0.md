```
cout << "Enter shoe style (one letter) :";
cin >> new_shoe.style;
cout << "Enter shoe price $";
cin >> new_shoe.price;
}
```

```
8. ShoeType discount(ShoeType old_record)
{
    ShoeType temp;
    temp.style = old_record.style;
    temp.price = 0.90 * old_record.price;
    return temp;
}
```

```
9. struct StockRecord
{
    ShoeType shoe_info;
    Date arrival_date;
};
```

```
10. StockRecord aRecord;
aRecord.arrival_date.year = 2006;
```

```
11. void DayOfYear::input()
{
    cout << "Enter month as a number :";
    cin >> month;
    cout << "Enter the day of the month :";
    cin >> day;
}
```

```
12. void Temperature::set(double new_degrees, char new_scale)
{
    degrees = new_degrees;
    scale = new_scale;
}
```

13. Both the dot operator and the scope resolution operator are used with member names to specify the class or struct of which the member name is a member. If class DayOfYear is as defined in Display 10.3 and today is an object of the class DayOfYear, then the member month may be accessed with the dot operator: today.month. When we give the definition of a member function, the scope resolution operator is used to tell the compiler that this function is the one declared in the class whose name is given before the scope resolution operator.