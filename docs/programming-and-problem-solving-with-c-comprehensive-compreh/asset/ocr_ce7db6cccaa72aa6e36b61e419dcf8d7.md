```
int main()
{
    string animalName;
    Animals inPatient;
    cout << "Enter the name of an animal." << endl;
    cout << "Enter Quit to stop." << endl;

    cin >> animalName;
    while ((toupper(animalName.at(0))) != 'Q')
    {
        cout << "You entered ";
        switch (StrToAnimal(animalName)) // Converts string to Animals
        {
            case RODENT : cout << "Rodent";
                break;
            case CAT    : cout << "Cat";
                break;
            case DOG    : cout << "Dog";
                break;
            case BIRD   : cout << "Bird";
                break;
            case REPTILE: cout << "Reptile";
                break;
            case HORSE  : cout << "Horse";
                break;
            case BOVINE : cout << "Bovine";
                break;
            case SHEEP  : cout << "Sheep";
        }
        cout << endl;
        cout << "Enter the name of an animal." << endl;
        cout << "Enter Quit to stop." << endl;
        cin >> animalName;
    }
}
```

# Named and Anonymous Data Types

The enumeration types we have looked at, Animals and Days, are called named types because their declarations included names for the types. Variables of these new data types are declared separately using the type identifiers Animals and Days.

C++ also lets us introduce a new type directly in a variable declaration. Instead of the declarations

```
enum CoinType {NICKEL, DIME, QUARTER, HALF_DOLLAR};
enum StatusType {OK, OUT_OF_STOCK, BACK_ORDERED};
```