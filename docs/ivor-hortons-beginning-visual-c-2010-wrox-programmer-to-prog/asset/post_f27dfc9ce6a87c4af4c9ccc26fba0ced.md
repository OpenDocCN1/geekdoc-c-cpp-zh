
```cpp
for(int i = 0 ; i < myName->NameCount ; i++)
    Console::WriteLine(L"Name {0} is {1}", i+1, myName[i]);
```

With this addition, you’ll see from the output for the new version of the program that the last name has, indeed, been updated by the statement assigning a new value to the property at index position `myName->NameCount-1`.

You could also try adding a named indexed property to the class:

```cpp
ref class Name
{
    // Code as before...

    // Indexed property to return initials
    property wchar_t Initials[int]
    {
        wchar_t get(int index)
        {
            if(index > Names->Length)
                throw gcnew Exception(L"Index out of range");
            return Names[index][0];
        }
    }
};
```

The indexed property has the name `Initials` because its function is to return the initial of a name specified by an index. You define a named indexed property in essentially the same way as a default indexed property, but with the property name replacing the default keyword.

To use this indexed property, add the following statements at the end of `main()` before the `return` statement:

```cpp
Console::Write(L"The initials are: ");
for(int i = 0 ; i < myName->NameCount ; i++)
    Console::Write(myName->Initials[i] + " ");
Console::WriteLine();
```

If you recompile the program and execute it once more, you see the following output.

```
Name 1 is Ebenezer
Name 2 is Isaiah
Name 3 is Ezra
Name 4 is Inigo
Name 5 is Oberwurst
The initials are: E.I.E.I.O.
```

The initials are produced by accessing the named indexed property in the `for` loop, and the output shows that they work as expected.

## More Complex Indexed Properties

As mentioned, indexed properties can be defined so that more than one index is necessary to access a value, and the indexes need not be numeric. Here's an example of a class with such an indexed property:

```cpp
enum class Day { Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday };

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

```cpp
Shop^ shop(gcnew Shop());
Console::WriteLine(shop->Opening[Day::Saturday, L"pm"]);
```

The first statement creates the Shop object and the second displays the opening time for the shop for Saturday afternoon. As you see, you just place the two index values for the property between square brackets and separate them by a comma. The output from the second statement is the string "14:30". If you can dream up a reason why you need them, you could also define indexed properties with three or more indexes in a class.

## Static Properties

Static properties are similar to static class members in that they are defined for the class and are the same for all objects of the class type. You define a static property by adding the static keyword in the definition of the property. Here's how you might define a static property in the Height class you saw earlier:

```cpp
value class Height
{
    // Code as before...
    public:
    static property String^ Units
    {
        String^ get() { return L"feet and inches"; }
    }
};
```

This is a simple property that makes available the units that are assumed by the class as a string. You access a static property by qualifying the property name with the name of the class, just as you would any other static member of the class:

```cpp
Console::WriteLine(L"Class units are {0}.", Height::Units);
```

Static class properties exist whether or not any objects of the class type have been created. This differs from instance properties, which are specific to each object of the class type. Of course, if you have defined a class object, you can access a static property using the variable name. If you have created a Height object with the name myHt, for example, you could output the value of the static Units property with the statement:

```cpp
Console::WriteLine(L"Class units are {0}.", myHt.Units);
```

For accessing a static property in a reference class through a handle to an object of that type, you would use the -> operator.

## Reserved Property Names

Although properties are different from fields, the values for properties still have to be stored somewhere and the storage locations need to be identified somehow. Internally, properties have names created for the storage locations that are needed, and such names are reserved in a class that has properties, so you must not use these names for other purposes.

If you define a scalar or named indexed property with the name NAME in a class, the names get_NAME and set_NAME are reserved in the class so you must not use them for other purposes. Both names are reserved regardless of whether or not you define the get() and set() functions for the property.

When you define a default indexed property in a class, the names get_Item and set_Item are reserved. The possibility of there being reserved names that use underscore characters is a good reason for avoiding the use of the underscore character in your own names in a C++/CLI program.

## initonly Fields

Literal fields are a convenient way of introducing constants into a class, but they have the limitation that their values must be defined when you compile the program. C++/CLI also provides initonly fields in a class that are constants that you can initialize in a constructor. Here's an example of an initonly field in a skeleton version of the Height class:

```cpp
value class Height
{
private:
    int feet;
    int inches;

public:
    initonly int inchesPerFoot;    // initonly field

    // Constructor
    Height(int ft, int ins) :
        feet(ft), inches(ins),    // Initialize fields
        inchesPerFoot(12)         // Initialize initonly field
    {}
}
```

Here, the initonly field has the name inchesPerFoot and is initialized in the initializer list for the constructor. This is an example of a non-static initonly field and each object will have its own copy, just like the ordinary fields, feet and inches. Of course, the big difference between initonly fields and ordinary fields is that you cannot subsequently change the value of an initonly field — after it has been initialized, it is fixed for all time. Note that you must not specify an initial value for a non-static initonly field when you declare it; this implies that you must initialize all non-static initonly fields in a constructor.

You don't have to initialize non-static initonly fields in the constructor's initializer list — you could do it in the body of the constructor:

```cpp
Height(int ft, int ins) :
    feet(ft), inches(ins),    // Initialize fields
{
    inchesPerFoot = 12;    // Initialize initonly field
}
```

Now, the field is initialized in the body of the constructor. You would typically pass the value for a non-static initonly field as an argument to the constructor rather than use an explicit literal, as we have done here, because the point of such fields is that their values are instance-specific. If the value is known when you write the code, you might as well use a literal field.

You can also define an initonly field in a class to be static, in which case, it is shared between all members of the class, and if it is a public initonly field, it's accessible by qualifying the field name with the class name. The inchesPerFoot field would make much more sense as a static initonly field — the value really isn't going to vary from one object to another. Here's a new version of the Height class with a static initonly field:

```cpp
value class Length
{
private:
    int feet;
    int inches;
```
