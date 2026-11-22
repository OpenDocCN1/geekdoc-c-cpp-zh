```
```csharp
bool exitProgram = false;
while (exitProgram != true)
{
    Console.Write("\nWhat is your name please? ");
    string name = Console.ReadLine();
    name = name.ToLower();
    if ((name.Equals("q")) || (name.Equals("quit")))
    {
        return; // Exit the program
    }
    bool customerExists = false;
    Person currentPerson = null;
    checkCustomerExists(personList, name, ref customerExists, ref currentPerson);
    if (customerExists == true)
    {
        Console.WriteLine("You are already registered {0}. Here is your order of ingredients in making your tea: ", name);
        currentPerson.teaMakingOrder();
    }
    else
    {
        Console.Write("What order do you make your tea? (Indicate in order by the first character of each ingredient): ");
        Console.Write("Hot Water(H)\nTea(T)\nSugar(S)\nMilk(M):");
        string teaOrder = Console.ReadLine();
        Person p1 = new Person(name);
        teaOrder = teaOrder.ToUpper();
        // Note, no great error checking here. Note the way the addition operator is
        // overloaded for delegates to support chaining the running of methods
        for (int k = 0; k < teaOrder.Length; k++)
        {
            if (teaOrder[k] == 'H') p1.teaMakingOrder += Person.Hotwater;
            if (teaOrder[k] == 'T') p1.teaMakingOrder += Person.Teabag;
            if (teaOrder[k] == 'M') p1.teaMakingOrder += Person.Milk;
            if (teaOrder[k] == 'S') p1.teaMakingOrder += Person.Sugar;
            personList.Add(p1);
        }
    }
}
}
}
```
```

| 7. Is a delegate a reference type or a value type? |
| A delegate is a reference type. Remember that it is an object that encapsulates a method. |