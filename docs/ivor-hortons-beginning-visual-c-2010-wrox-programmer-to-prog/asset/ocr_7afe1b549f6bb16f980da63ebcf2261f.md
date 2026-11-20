# More Complex Indexed Properties

As mentioned, indexed properties can be defined so that more than one index is necessary to access a value, and the indexes need not be numeric. Here's an example of a class with such an indexed property:

```
enum class Day(Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday);

// Class defining a shop
ref class Shop
{
public:
    property String^ Opening[Day, String^]    // Opening times
    {
        String^ get(Day day, String^ AmOrPm)
        {
            switch(day)
            {
                case Day::Saturday:    // Saturday opening:
                    if(L"am" == AmOrPm)
                        return L"9:00";    // morning is 9 am
                    else
                        return L"14:30";    // afternoon is 2:30 pm
                    break;
                case Day::Sunday:    // Saturday opening:
                    return L"closed";    // closed all day
                    break;
                default:
                    if(L"am" == AmOrPm)    // Monday to Friday opening:
                        return L"9:30";    // morning is 9:30 am
                    else
                        return L"14:00";    // afternoon is 2 pm
                    break;
            }
        }
    }
};
```

The class representing a shop has an indexed property specifying opening times. The first index is an enumeration value of type Day that identifies the day of the week, and the second index is a handle to a string that determines whether it is morning or afternoon. You could output the Opening property value for a Shop object like this:

```
Shop^ shop(gcnew Shop());
Console::WriteLine(shop->Opening[Day::Saturday, L"pm"]);
```

The first statement creates the Shop object and the second displays the opening time for the shop for Saturday afternoon. As you see, you just place the two index values for the property between square brackets and separate them by a comma. The output from the second statement is the string "14:30". If you can dream up a reason why you need them, you could also define indexed properties with three or more indexes in a class.