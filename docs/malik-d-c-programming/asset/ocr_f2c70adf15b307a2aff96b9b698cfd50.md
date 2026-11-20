```
void feetAndInchesToMetersAndCent(int f, int in,
                                  int& mt, int& ct)
{
   int inches;

   inches = f * INCHES_IN_FOOT + in;
   ct = static_cast<int>(inches * CONVERSION);
   mt = ct / CENTIMETERS_IN_METER;
   ct = ct % CENTIMETERS_IN_METER;
}
```

```
void metersAndCentToFeetAndInches(int mt, int ct,
                                  int& f, int& in)
{
   int centimeters;

   centimeters = mt * CENTIMETERS_IN_METER + ct;
   in = static_cast<int>(centimeters / CONVERSION);
   f = in / INCHES_IN_FOOT;
   in = in % INCHES_IN_FOOT;
}
```

Sample Run: In this sample run, the user input is shaded.

```
Enter---
1: To convert from feet and inches to meters and centimeters.
2: To convert from feet and meters and centimeters to feet and inches.
99: To quit the program.
2
Enter meters and centimeters: 4 25
4 meter(s), 25 centimeter(s) = 13 feet(foot), 11 inch(es).
Enter---
1: To convert from feet and inches to meters and centimeters.
2: To convert from feet and meters and centimeters to feet and inches.
99: To quit the program.
1
Enter feet and inches: 15 8
15 feet(foot), 8 inch(es) = 4 meter(s), 77 centimeter(s).
Enter---
1: To convert from feet and inches to meters and centimeters.
2: To convert from feet and meters and centimeters to feet and inches.
99: To quit the program.
99
```

The do...while loop in the function main continues to execute as long as the user has not entered 99, which allows the user to run the program as long as the user wishes. The preceding output is self-explanatory.