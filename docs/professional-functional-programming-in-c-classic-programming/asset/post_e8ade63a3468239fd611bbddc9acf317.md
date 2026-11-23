
| ENUMERABLE FUNCTION | LANGUAGE INTEGRATED |
| :--- | :--- |
| Aggregate | |
| All | |
| Any | |
| Average | |
| Contains | |
| Count | |
| Distinct | |
| GroupBy | group... by |
| GroupJoin | |
| Intersect | |
| Join | join... on |
| Max | |
| Min | |
| OrderBy | orderby |
| OrderByDescending | orderby... descending |
| Reverse | |
| Select | select |
| SelectMany | select |
| Skip | |
| Sum | |
| Take | |
| ThenBy | |
| Union | |
| Where | where |

On the basis of a slightly more complex data class, here is an example that uses a combination of sorting, grouping, and selecting:

```
public class CountryInfo {
    public CountryInfo(string name, int areaKM2, int population) {
        this.Name = name;
        this.AreaKM2 = areaKM2;
        this.Population = population;
    }
    public string Name { get; set; }
    public int AreaKM2 { get; set; }
    public int Population { get; set; }

    public override string ToString() {
        return String.Format("{0}, Area km^2: {1}, Population: {2}", Name, AreaKM2, Population);
    }
}
```

...

```
var list = new CountryInfoList();

var grouplist =
from info in list
orderby info.Population
group info by info.Population / 1000000
into g
select new {
Group = g,
PopulationGroup = g.Key,
MaxPopulation = g.Max(info => info.Population)
};
```

```
var grouplist_2 = list.
OrderBy(i => i.Population).
GroupBy(i => i.Population / 1000000).
Select(g => new {
Group = g.Key,
PopulationGroup = g.Key,
MaxPopulation = g.Max(info => info.Population)
});
```

The example uses yet another C# 3.0 language feature: anonymous types. These were introduced to cover query scenarios that require projection. Projection is used to create a result set from one or more sources, where the result set combines pieces of information that are not available in the same shape from the source. Grouping is one example of this, and joining is another:

```
var countries = new CountryInfoList();
var people = new CountryPerson[] {
new CountryPerson(Name = "Bert Bott", Country="Brazil"),
new CountryPerson(Name = "Jill Jones", Country = "Cameroon")
};
```

```
var joinedList =
from person in people
join country in countries
on person.Country equals country.Name
select new {
Name = person.Name,
Country = person.Country,
Population = country.Population
});
```

```
var joinedList2 =
people.Join(countries, p => p.Country, c => c.Name,
(p, c) => new {
Name = p.Name,
Country = c.Country,
Population = c.Population
}));
```

Anonymous types are also persistent data types, in the sense discussed in Chapter 16 about immutable data. Unfortunately they are restricted to quite specific use cases because they have no name, but they are yet another piece in the puzzle of LINQ.

LINQ to Objects is a very well-constructed system. The functions that implement the querying features are all functionally pure, and modeled after the higher order functions many functional environments have provided for a long time. They use lambda expressions as a means of abstraction, which helps to make them entirely type agnostic. The functions build heavily on the support for iterators in the .NET interfaces IEnumerable<T> and IEnumerator<T> as well as the C# 2.0 iterator features.

With the help of the extension method feature, chains can be built — functional languages often provide special chaining syntax support, and monads go in the same direction. Finally, features like anonymous types and the var keyword work together to add projection functionality that programmers are familiar with when writing queries.

## LINQ to a Query Backend

Expression trees (the basics of which were discussed in Chapter 7) provide an understanding of “code as data.” An interesting aspect of their implementation in C# is the fact that a caller doesn’t know, or care, whether an expression he’s passing in to another function is stored as an executable expression or as an expression tree. Take a look at this piece of code:

```
namespace Compiled {
public static class IntExtensionsCompiled {
public static int Mangle(this int value, Func<int, int> mangler) {
return mangler(value);
}
}
}
```

This is an extension method that takes a lambda expression and calls it on the value. You can use it like this:

```
namespace ManglerDemo {
using Compiled;
public class ManglerTesterCompiled {
public static void ShowIt() {
    int val = 42;

    // result will be 42*42 here
    int result = val.Mangle(x => x * x);
    Console.WriteLine(result);
}
}
```

The extension method Mangle could just as well be implemented like this:

```
namespace Expressions {
    public static class IntExtensionsExpressions {
        public static int Mangle(this int value, Expression<Func<int, int>> mangler) {
            // let's just leave the mangler before we do anything with it
            Func<int, int> mangledMangler =
                Expression.Lambda<Func<int, int>>(
                    Expression.Add(mangler.Body, Expression.Constant(23)),
                    mangler.Parameters).Compile();

            return mangledMangler(value);
        }
    }
}
```

In this case, the variable that accepts the delegate is of type Expression<Func<int, int>> instead of just Func<int, int>. This instructs the C# compiler to receive and store the argument as an expression tree instead of a compiled delegate. As a result, the expression can be analyzed and even modified before it is eventually executed.

What is the caller going to look like in this case? Like this:

```
namespace ManglerDemo {
    using Expressions;

    public class ManglerTesterExpressions {
        public static void ShowIt() {
            int val = 42;

            // result will be 42*42 + 23 - but
            // my own code is exactly the same as before!
            int result = val.Mangle(x => x * x);
            Console.WriteLine(result);
        }
    }
}
```

This is almost exactly the same as before. The only difference is that the using line pulls in the namespace Expressions instead of Compiled. That's sufficient for the resolution mechanisms to find a different extension method called Mangle, which even has a slightly different parameter type. From the caller side, this is invisible, and so is the fact that the delegate that is passed in is changed before it is executed.

In the case of LINQ, this fact is used for an interesting purpose. It allows the LINQ infrastructure to take a delegate, which was passed in to those LINQ methods you saw early in this chapter — Where(), Select(), GroupBy(), and so on — and pass it into a process of parsing and translating the expression. It is perfectly possible that the expression never gets executed in its literal form, but instead it is translated into a different language to make its execution more efficient.

This is, in a nutshell, what LINQ does to execute queries you write in C# code as SQL queries on the database server. Because the system is based on interfaces that you can implement in your own types, it is extensible, and there are now lots of independent LINQ providers that allow you to query all sorts of data stores through LINQ — third-party ORM tools, for example, but also data sources like Amazon or Twitter.

## Parallelization

With the inclusion of the Parallel Extensions (PFX) in .NET 4.0, LINQ has become a great example of how easy parallelization can be with a purely functional API. There is a helper function, AsParallel(), which converts an IEnumerable<T> into an object called ParallelQuery<T>. The effect of this is that a different set of extension methods applies to the object after the conversion, in this case those from the class ParallelEnumerable. These extension methods have the same names as the ones shown earlier in the Enumerable class, so that once more the calling code looks the same as before. But the methods work differently in that they automatically partition the source sequence and run several parallel tasks instead of just one sequential one. This feature is known as PLINQ, or Parallel LINQ.

> PFX uses clever algorithms to figure out how Task instances are eventually parallelized — or in fact, if they are parallelized at all — on any given hardware. PLINQ doesn't influence this directly; it just interfaces with the PFX infrastructure by running Tasks.

For example, here's some code for an iterator:

```
static IEnumerable<int> GetValues() {
    int i = 0;
    while (i < 20) {
        Console.WriteLine("{0} Returning {1}", Task.CurrentId, i);
        yield return i++;
    }
}
```

The output line includes a value retrieved from the PFX infrastructure, the ID of the currently executing task. (This is a value of type int?; it is null when the code is not running in a Task instance.) Here's a normal LINQ call to calculate the sum of the values from the iterator, and its output:

```
Console.WriteLine(GetValues().Sum());
```

0 Returning 0
