# Problem-Solving Case Study

```
```cpp
void EvaluateBloodPressure(ofstream& healthProfile, string name);
// This function gets blood pressure readings (systolic/diastolic)
// and prints out a health message based on their values
// on file healthProfile.
// Pre: Input file has been successfully opened
int main()
{
    // Declare and open the output file
    ofstream healthProfile;
    healthProfile.open("Profile");
    string name;
    name = Name();
    // Write patient's name on output file
    healthProfile << "Patient's name " << name << endl;
    // Evaluate the patient's statistics
    EvaluateCholesterol(healthProfile, name);
    EvaluateBMI(healthProfile, name);
    EvaluateBloodPressure(healthProfile, name);
    healthProfile << endl;
    healthProfile.close();
    return 0;
}
//**********************************************************************
```
```

```
```cpp
string Name()
// This function inputs a name and returns it in first,
// middle initial, and last order
{
    // Declare the patient's name
    string firstName;
    string lastName;
    char middleInitial;
    // Prompt for and enter the patient's name
    cout << "Enter the patient's first name: ";
    cin >> firstName;
    cout << "Enter the patient's last name: ";
    cin >> lastName;
    cout << "Enter the patient's middle initial: ";
    cin >> middleInitial;
    return firstName + ". " + middleInitial + ". " + lastName;
}
//**********************************************************************
```
```