Let’s look at this in a little more detail. The formatting of this, with **from**, **where**, and **select** each starting on a new line, is the most common way of writing this. It helps to keep the different parts separated, and I’d recommend following it.

The **from** part sets up where we’re getting data from. In this case, the **allPeople** list. We also give a name to any particular item in the list (**person**, in this case) which we’ll be able to use throughout the rest of the query.

The **where** part does our filtering. Here, we’re grabbing anyone with an age of 18 or higher.

The last part, with the **select** keyword, indicates what to choose as a part of the results. In this case, the whole **Person** object.

This could have been done procedurally, with a loop and an **if** statement. It would look like this:

```
List<Person> adults = new List<Person>();
foreach (Person person in allPeople)
{
    if (person.Age >= 18)
        adults.Add(person);
}
```

But even this simple example is probably easier to understand with the query expression, and, as we get more complicated, the procedural loop and **if** statement gets harder to read faster than the query expression does. So while it may take a little getting used to, queries are a very nice feature of C#.

One other important thing to keep in mind is that you are not allowed to modify the original list during a query statement. Doing so will cause the program to crash.

# ## More Complicated where Clauses

As we move along to more sophisticated queries, one of the first things we’ll want to do is be able to make the **where** clause (the part after the **where** keyword, which does the filtering) more complicated.

You are allowed to combine multiple things into one, using the standard **&&** and **||** operators:

```
// In the state of California, kids need a child restraint
// in a car, if under 5 or under 60 pounds.
IEnumerable<Person> kidsNeedingChildRestraints = 
    from person in allPeople
    where person.Age <= 5 || person.Weight < 60
    select person;
```

You are also allowed to use multiple **where** clauses, which all have to be true for it to count (essentially an implicit **&&**):

```
// In the state of Utah, you need a booster seat if they are 8 or younger and also
// less than 57 inches tall. (We’ll assume the height variable is in inches for now.)
IEnumerable<Person> kidsNeedingChildRestraints = 
    from person in allPeople
    where person.Age <= 8
    where person.Height < 57
    select person;
```