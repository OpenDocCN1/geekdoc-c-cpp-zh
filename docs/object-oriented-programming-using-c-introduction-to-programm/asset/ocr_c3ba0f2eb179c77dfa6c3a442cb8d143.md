# # USING CONSTRUCTOR PARAMETERS

In the following set of steps, you write a main() function that instantiates several objects of the Pizza class that you defined earlier. You also create objects that use all, some, and none of the constructor default values.

+   1. Open the Pizza.cpp file if it is not still open. Immediately save the file as Pizza2.cpp in your Chapter08 folder.

+   2. Delete the main() function in the Pizza2 file, and replace it with the following main() function that declares four Pizza objects. Declare a standard Pizza that uses all three constructor default values. Declare three other Pizza objects that use two, one, and no default values, respectively.

```
int main()
{
    Pizza stdPizza;
    Pizza special("pineapple");
    Pizza deluxeSpecial("sausage", 16);
    Pizza veryDeluxeSpecial("lobster", 20, 17.99);
}
```

+   3. Add statements to display each Pizza, then add a closing curly brace for the main() function.

```
cout << "The standard pizza is: ";
stdPizza.displayValues();
cout << "Today's special is: ";
special.displayValues();
cout << "The deluxe special is: ";
deluxeSpecial.displayValues();
cout << "And the very deluxe special is: ";
veryDeluxeSpecial.displayValues();
}
```

+   4. Save the program again, then compile and run it. The output looks like Figure 8-30, and shows that each Pizza object uses any arguments passed to it upon construction. The output also shows that each Pizza object uses default values for any arguments not passed.

![](bbox=[0.176, 0.762, 0.947, 0.882])

Figure 8-30 Output of the Pizza2 program