```
cout << "Enter weight in pounds: ";
double weight;
cin >> weight; // input weight
// Prompt the user to enter height in inches
cout << "Enter height in inches: ";
double height;
cin >> height; // input height
const double KILOGRAMS_PER_POUND = 0.45359237; // Constant
const double METERS_PER_INCH = 0.0254; // Constant
// Compute BMI
double weightInKilograms = weight * KILOGRAMS_PER_POUND;
double heightInMeters = height * METERS_PER_INCH;
double bmi = weightInKilograms / (heightInMeters * heightInMeters);
// Display result
cout << "BMI is " << bmi << endl;
if (bmi < 18.5)
    cout << "Underweight" << endl;
else if (bmi < 25)
    cout << "Normal" << endl;
else if (bmi < 30)
    cout << "Overweight" << endl;
else
    cout << "Obese" << endl;
return 0;
}
```

![](bbox=[0.105, 0.565, 0.735, 0.655])

| Line# | weight | height | weightInKilograms | heightInMeters | bmi | Output |
|---|---|---|---|---|---|---|
| 9 | 146 | | | | | |
| 14 | | 70 | | | | |
| 20 | | | 66.22448602 | | | |
| 21 | | | | 1.778 | | |
| 22 | | | | | 20.9486 | |
| 26 | | | | | | BMI is |
| 32 | | | | | | 20.9486 Normal |

Two constants KILOGRAMS_PER_POUND and METERS_PER_INCH are defined in lines 16–17. Using constants here makes the program easy to read.
You should test the program by entering input that covers all possible cases for BMI to ensure that the program works for all cases.