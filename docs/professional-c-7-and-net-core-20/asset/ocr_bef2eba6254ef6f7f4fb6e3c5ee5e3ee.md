This chapter starts with a simple LINQ query before diving into the full potential of LINQ. The C# language offers integrated query language that is converted to method calls. This section shows you how the conversion looks so you can use all the possibilities of LINQ.

# Lists and Entities

The LINQ queries in this chapter are performed on a collection containing Formula-1 champions from 1950 to 2016. This data needs to be prepared with classes and lists within a .NET Standard library.

This library makes use of these namespaces:

+   - System
+   - System.Collections.Generic

For the entities, the type Racer is defined. Racer defines several properties and an overloaded ToString method to display a racer in a string format. This class implements the interface IFormattable to support different variations of format strings, and the interface IComparable<Racer>, which can be used to sort a list of racers based on the LastName. For more advanced queries, the class Racer contains not only single-value properties such as FirstName, LastName, Wins, Country, and Starts, but also properties that contain a collection, such as Cars and Years. The Years property lists all the years of the championship title. Some race results contain more than one racer. This property is used to list all the cars used by the driver during the title years (code file DataBase/Racer.cs):

```
public class Racer : IComparable<Racer>, IFormattable
{
    public Racer(string firstName, string lastName, string country,
        int starts, int wins)
    {
        this(FirstName, lastName, country, starts, wins, null) { }
    }

    public Racer(string firstName, string lastName, string country,
        int starts, int wins, IEnumerable<int> years, IEnumerable<string> cars)
    {
        FirstName = firstName;
        LastName = lastName;
        Country = country;
        Starts = starts;
        Wins = wins;
        Years = years == null ? new List<int>(years) : new List<int>();
        Cars = cars == null ? new List<string>(cars) : new List<string>();
    }

    public string FirstName { get; }
    public string LastName { get; }
    public int Wins { get; }
    public string Country { get; }
    public int Starts { get; }
    public IEnumerable<string> Cars { get; }
    public IEnumerable<int> Years { get; }

    public override string ToString() => $"{FirstName} {LastName}";
    public int CompareTo(Racer other) => LastName.Compare(other?.LastName);
    public string ToString(string format) => ToString(format, null);

    public string ToString(string format, IFormatProvider formatProvider)
    {
        switch (format)
        {
            case null:

```