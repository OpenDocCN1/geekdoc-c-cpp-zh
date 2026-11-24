# BIRD.

You can also use values of an enumeration type in a Switch statement. Because RODENT, CAT, and so on are literals, they can appear in case labels:

```
switch (inPatient)
{
    case RODENT :
    case CAT    :
    case DOG    :
    case BIRD   :   cout << "Cage ward";
                    break;
    case REPTILE:   cout << "Terrarium ward";
                    break;
    case HORSE  :
    case BOVINE :
    case SHEEP  :   cout << "Barn";
}
```

# Input and Output

Stream I/O is defined only for the basic built-in types (int, float, and so on), but not for user-defined enumeration types. Values of enumeration types must be input or output indirectly.

To input values, one strategy is to read a string that spells one of the constants in the enumeration type. The idea is to input the string and translate it to one of the literals in the enumeration type by looking at only as many letters as are necessary to determine what the string is.

For example, the veterinary clinic program could read the kind of animal as a string, then assign one of the values of type Animals to that patient. Cat, dog, horse, and sheep can be determined by their first letter. Bovine, bird, rodent, and reptile cannot be determined until the second letter is examined. The following program fragment reads in a string representing an animal name and converts it to one of the values in type Animals: