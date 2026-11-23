
```csharp
private readonly EmployeeId id;

public Employee(EmployeeId id, string name, decimal salary)
{
    this.id = id;
    this.name = name;
    this.salary = salary;
}

public override string ToString()
{
    return String.Format("{0}: (1, -20) {2:C}",
        id.ToString(), name, salary);
}
}
```

code snippet DictionarySample/Employee.cs

In the Main() method of the sample application, a new Dictionary<TKey, TValue> instance is created, where the key is of type EmployeeId and the value is of type Employee. The constructor allocates a capacity of 31 elements. Remember, the capacity is based on prime numbers. However, when you assign a value that is not a prime number, you don’t need to worry. The Dictionary<TKey, TValue> class itself takes the next prime number that follows the integer passed to the constructor to allocate the capacity. The employee objects and IDs are created and added to the dictionary with the Add() method. Instead of using the Add() method, you can also use the indexer to add keys and values to the dictionary as shown with the employees Dale and Jeff:

```csharp
static void Main()
{
    var employees = new Dictionary<EmployeeId, Employee>(31);

    var idKyle = new EmployeeId("T3755");
    var kyle = new Employee(idKyle, "Kyle Bush", 5443890.00m);
    employees.Add(idKyle, kyle);
    Console.WriteLine(kyle);

    var idCarl = new EmployeeId("F3547");
    var carl = new Employee(idCarl, "Carl Edwards", 5597120.00m);
    employees.Add(idCarl, carl);
    Console.WriteLine(carl);

    var idJimmie = new EmployeeId("C3386");
    var jimmie = new Employee(idJimmie, "Jimmie Johnson", 5024710.00m);
    employees.Add(idJimmie, jimmie);
    Console.WriteLine(jimmie);

    var idDale = new EmployeeId("C3323");
    var dale = new Employee(idDale, "Dale Earnhardt Jr.", 3522740.00m);
    employees[idDale] = dale;
    Console.WriteLine(dale);

    var idJeff = new EmployeeId("C3234");
    var jeff = new Employee(idJeff, "Jeff Burton", 3879540.00m);
    employees[idJeff] = jeff;
    Console.WriteLine(jeff);
}
```

code snippet DictionarySample/Program.cs

After the entries are added to the dictionary, inside a while loop employees are read from the dictionary. The user is asked to enter an employee number to store in the variable userInput. The user can exit the application by entering X. If the key is in the dictionary, it is examined with the TryGetValue() method of the Dictionary<TKey, TValue> class. TryGetValue() returns true if the key is found and false otherwise. If the value is found, the value associated with the key is stored in the employee variable. This value is written to the console.

You can also use an indexer of the Dictionary<TKey, TValue> class instead of TryGetValue() to access a value stored in the dictionary. However, if the key is not found, the indexer throws an exception of type KeyNotFoundException.

```csharp
while (true)
{
    Console.Write("Enter employee id (X to exit)> ");
    var userInput = Console.ReadLine();
    userInput = userInput.ToUpper();
    if (userInput == "X") break;

    EmployeeId id;
    try
    {
        id = new EmployeeId(userInput);

        Employee employee;
        if (!employees.TryGetValue(id, out employee))
        {
            Console.WriteLine("Employee with id {0} does not exist", id);
        }
        else
        {
            Console.WriteLine(employee);
        }
    }
    catch (EmployeeIdException ex)
    {
        Console.WriteLine(ex.Message);
    }
}
}
```

Running the application produces the following output:

```
Enter employee id (X to exit)> C1846
C00284: Jimmie Johnson, $ 5,024,710.00
Enter employee id (X to exit)> F5947
F003547: Carl Edwards $ 5,597,120.00
Enter employee id (X to exit)> X
Press any key to continue . . .
```

## Lookup

Dictionary<TKey, TValue> supports only one value per key. The class Lookup<TKey, TElement> resembles a Dictionary<TKey, TValue> but maps keys to a collection of values. This class is implemented in the assembly System.Core and defined with the namespace System.Linq.

Lookup<TKey, TElement> cannot be created as a normal dictionary. Instead, you have to invoke the method ToLookup() that returns a Lookup<TKey, TElement> object. The method ToLookup() is an extension method that is available with every class implementing IEnumerable<T>. In the following example, a list of Racer objects is filled. Because `List<T>` implements `IEnumerable<T>`, the `ToLookup()` method can be invoked on the racers list. This method requires a delegate of type `Func<TSource, TKey>` that defines the selector of the key. Here the racers are selected based on the country by using the Lambda expression `r => r.Country`. The `foreach` loop accesses only the racers from Australia by using the indexer.

You can read more about extension methods in Chapter 11, "Language Integrated Query." Lambda expressions are explained in Chapter 8.

```csharp
var racers = new List<Racer>();
racers.Add(new Racer("Vettel", "Germany", 27));
racers.Add(new Racer("Alonso", "Spain", 31));
racers.Add(new Racer("Rosberg", "Germany", 27));
racers.Add(new Racer("Hamilton", "United Kingdom", 27));
racers.Add(new Racer("Button", "United Kingdom", 32));
racers.Add(new Racer("Massa", "Brazil", 30));
racers.Add(new Racer("Raikkonen", "Finland", 32));
var lookupRacers = racers.ToLookup(r => r.Country);
foreach (Racer r in lookupRacers["Australia"])
{
    Console.WriteLine(r);
}
```

code snippet LookupSample/Program.cs

The output shows the racers from Australia:

Alan Jones
Jack Brabham

## Sorted Dictionary

SortedDictionary<TKey, TValue> is a binary search tree where the items are sorted based on the key. The key type must implement the interface IComparable<TKey>. If the key type is not sortable, you can also create a comparer implementing IComparer<TKey> and assign the comparer as a constructor argument of the sorted dictionary.

Earlier in this chapter you read about SortedList<TKey, TValue>, SortedDictionary<TKey, TValue> and SortedList<TKey, TValue> have similar functionalities. But because SortedList<TKey, TValue> is implemented as a list that is based on an array and SortedDictionary<TKey, TValue> is implemented as a dictionary, the classes have different characteristics:

- SortedList<TKey, TValue> uses less memory than SortedDictionary<TKey, TValue>.
- SortedDictionary<TKey, TValue> has faster insertion and removal of elements.
- When populating the collection with already sorted data, SortedList<TKey, TValue> is faster, if capacity changes are not needed.

SortedList consumes less memory than SortedDictionary. SortedDictionary is faster with inserts and with the removal of unsorted data.

## SETS

A collection that contains only distinct items is known by the term set. .NET 4 includes two sets, HashSet<T> and SortedSet<T>, that both implement the interface ISet<T>. HashSet<T> contains an unordered list of distinct items; with SortedSet<T> the list is ordered.

The ISet<T> interface offers methods to create a union of multiple sets, an intersection of sets, or give information if one set is a super- or subset of another.

With the sample code, three new sets of type string are created and filled with Formula-1 cars. The HashSet<T> class implements the ICollection<T> interface. However, the Add() method is implemented explicitly and different Add() method is offered by the class as you can see here. The Add() method differs by the return type; a Boolean value is returned to give you the information if the element was already in the set, it is not added, and false is returned.

```csharp
var companyTeams = new HashSet<string>()
{
    "Ferrari", "McLaren", "Toyota", "BMW", "Renault"
};
var traditionalTeams = new HashSet<string>()
{
    "Williams", "McLaren", "Ferrari"
};
var privateTeams = new HashSet<string>()
{
    "Red Bull", "Toro Rosso", "Force India", "Brawn GP"
};

if (privateTeams.Add("Williams"))
    Console.WriteLine("Williams added");
if (!companyTeams.Add("McLaren"))
    Console.WriteLine("McLaren was already in this set");
```

The result of these two Add() methods is written to the console:

Williams added

McLaren was already in this set

The methods IsSubsetOf() and IsSupersetOf() compare a set with a collection that implements the IEnumerable<T> interface and returns a Boolean result. Here, IsSubsetOf() verifies if every element in traditionalTeams is contained in companyTeams, which is the case; IsSupersetOf() verifies whether traditionalTeams has any additional elements compared to companyTeams:

```csharp
if (traditionalTeams.IsSubsetOf(companyTeams))
{
    Console.WriteLine("traditionalTeams is subset of companyTeams");
}
if (companyTeams.IsSupersetOf(traditionalTeams))
{
    Console.WriteLine("companyTeams is a superset of traditionalTeams");
}
```

The output of this verification is shown here:

traditionalTeams is a subset of companyTeams

companyTeams is a superset of traditionalTeams

Williams is a traditional team as well, and that's why this team is added to the traditionalTeams collection:

```csharp
traditionalTeams.Add("Williams");
if (privateTeams.Overlap(traditionalTeams))
{
    Console.WriteLine("At least one team is the same with the " +
    "traditional and private teams");
}
```
