Anything that we might want to do with query expressions could also have been done with procedural stuff like loops and **if** statements. But there are lots of things that are just flat out more readable with query expressions, and so it is important to know about it as you learn C#.

If you're brand new to C# or programming in general, all I really expect you to get out of this chapter is that this feature exists, so that you aren't surprised when you see it pop up, and also to give you some practice making some really simple query expressions.

If you're familiar with SQL, much of what we're going to see here should be very familiar to you. In fact, you'll probably breeze through this chapter and think, *Awesome! I can totally use my SQL knowledge in C#!* This chapter focuses on using query expressions on C# collections, not SQL databases. But everything you see here could be used to work against SQL databases too, if you get things set up correctly. While I can't cover everything in this chapter, what you'll want to look into is called LINQ to SQL.

# LINQ and Query Expressions

Query expressions are done using *Language Integrated Query* (abbreviated LINQ, pronounced “link”). In Visual Studio, you’ve probably seen many of the classes you’ve create showing a **using** directive saying **using System.Linq.** Perhaps you’ve wondered what that’s for. That directive brings in the world of LINQ to do query expressions!

# Creating a Simple Query Expression

The purpose of a query expression is to take a set of data and retrieve a subset of that data in a new collection, with the possibility of retrieving the results in a specific order or grouping.

We’ll start simple and discuss how to make more sophisticated query statements a little at a time.

Let’s start with something really basic. For these examples, let’s say you have a **Person** class like this:

```
```
public class Person
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public int Age { get; set; }
    public int Height { get; set; }
    public int Weight { get; set; }
}
```
```

And of course, you have a collection (it has to implement the **IEnumerable** interface) of these; let’s say they’re in a **List<Person>**: List<Person> allPeople = new List<Person>(); // Add a bunch of people here...

Using this list, you can create a query expression to retrieve all people over the age of 18, using the combination of the **from**, **where**, and **select** keywords:

```
```
IEnumerable<Person> adults =
    from person in allPeople
    where person.Age >= 18
    select person;
```
```

Ta-dal! Your first LINQ query expression!