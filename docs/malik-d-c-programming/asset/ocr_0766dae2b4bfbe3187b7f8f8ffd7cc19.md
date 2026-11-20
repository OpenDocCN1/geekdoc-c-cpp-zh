```
do
{
    showChoices();
    cin >> choice;
    cin << endl;
    switch (choice)
    {
    case 1:
        cout << "Enter feet and inches: ";
        cin >> feet >> inches;
        cout << endl;
        feetAndInchesToMetersAndCentimeters(feet, inches,
                                            meters, centimeters);
        cout << feet << " feet(" << inches << " inches) = "
             << meters << " meter(s), "
             << centimeters << " centimeter(s)." << endl;
        break;
    case 2:
        cout << "Enter meters and centimeters: ";
        cin >> meters >> centimeters;
        cout << endl;
        metersAndCentimetersToFeetAndInches(meters, centimeters,
                                            feet, inches);
        cout << meters << " meter(s), "
             << centimeters << " centimeter(s) = "
             << feet << " feet(" << inches << " inches)."
             << endl;
        break;
    case 99:
        break;
    default:
        cout << "Invalid input." << endl;
    }
}
while (choice != 99);
return 0;
}
```

```
void showChoices()
{
    cout << "Enter--" << endl;
    cout << "1: To convert from feet and inches "
         << "and centimeters." << endl;
    cout << "2: To convert from meters and centimeters to feet "
         << "and inches." << endl;
    cout << "99: To quit the program." << endl;
}
```