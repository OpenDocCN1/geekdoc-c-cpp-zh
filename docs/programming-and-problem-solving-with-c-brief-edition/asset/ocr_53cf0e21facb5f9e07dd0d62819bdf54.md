# Problem-Solving Case Study

```
{
    const int BMI_CONSTANT = 703; // Constant in English formula
    int pounds;
    int inches;

    // Enter the patient's weight and height
    cout << "Enter the weight in pounds for " << name << ": ";
    cin >> pounds;
    cout << "Enter the height in inches for " << name << ": ";
    cin >> inches;
    int bodyMassIndex = pounds * BMI_CONSTANT / (inches * inches);

    healthProfile << "Body Mass Index Profile" << endl
        << " Weight: " << pounds << " Height: "
        << inches << endl;

    // Print bodyMassIndex
    healthProfile << "Body mass index is " << bodyMassIndex
        << endl;
    healthProfile << "Interpretation of BMI " << endl;

    // Print interpretation of BMI
    if (bodyMassIndex < 20)
        healthProfile << " Underweight"
        << endl;
    else if (bodyMassIndex <= 25)
        healthProfile << " Normal" << endl;
    else if (bodyMassIndex <= 30)
        healthProfile << " Overweight"
        << endl;
    else
        healthProfile << " Obese"
        << endl;
}
```

```
void EvaluateBloodPressure(ofstream& healthProfile, string name)
    // This function gets blood pressure readings (systolic/diastolic)
    // and prints out a health message based on their values
    // on file healthProfile.
{
    // Declare the blood pressure readings
    int systolic;
    int diastolic;

    // Enter the patient's blood pressure readings
    cout << "Enter the systolic blood pressure reading for "
        << name << ": ";
    cin >> systolic;
    cout << "Enter the diastolic blood pressure reading for "
        << name << ": ";
    cin >> diastolic;
```