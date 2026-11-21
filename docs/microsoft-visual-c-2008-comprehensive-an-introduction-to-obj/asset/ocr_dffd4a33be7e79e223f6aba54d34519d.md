```
public Car(string make, string model, double price)
{
    Make = make;
    Model = model;
    Price = price;
}
```

**NOTE**
You learned the code-saving technique of creating one constructor from another using the this reference in Chapter 7.

+   3. Create a ToString() method for the Car class so that it overrides the object class version and returns useful Car information.

```
public override string ToString()
{
    return(Make + " " + Model + " $" + Price);
}
```

+   4. Create a DataEntry() method for the Car class. It prompts the user for and accepts data for each Car field. Then add a closing curly brace for the Car class.

```
public void DataEntry()
{
    Console.Write("Enter the make >> ");
    Make = Console.ReadLine();
    Console.Write("Enter the model >> ");
    Model = Console.ReadLine();
    Console.Write("Enter the price >> ");
    Price = Convert.ToDouble(Console.ReadLine());
}
```

+   5. Save the file as Car.cs.

# MODIFYING THE BUILD AND SEARCH PROGRAM
TO USE A LIST<T> OF OBJECTS

Next, you will make minor alterations to the BuildAndSearchListWithInt program so it can use your own Car objects instead of integers. This will help you to understand that the List<T> class can work with all data types.

To modify the BuildAndSearchListWithInt program so that it can use Car objects:

+   1. Open the BuildAndSearchListWithInt.cs file in your text editor. Make the shaded changes shown in Figure 20-33. The changes are very minor. The references to int are changed to Car, the DataEntry() method is called differently because it is a member of the Car class, and the comparison in the predicate method uses a Car's price to make the under-2000 comparison.