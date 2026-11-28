![](bbox=[0.34, 0.07, 0.66, 0.26])

Once your file encounters a type definition like this, it marks it as the end of your main method, and no further statements can come afterward. But you can add as many types to the bottom of your file as you want. Some people prefer putting new type definitions, like an enumeration, into separate `.cs` files. We'll cover that in Level 33, but feel free to jump ahead and read that section if you think you'd prefer separate files.

Whitespace does not matter, so the following style is also typical:

```
enum Season
{
    Winter,
    Spring,
    Summer,
    Fall
}
```

The first item you list will be the enumeration’s default value, so choose it wisely.

# ### Using an Enumeration

With our **Season** enumeration defined, we can use it like any other type. For example, we can declare a variable whose type is **Season**:

```
Season current;
```

The compiler can now help us enforce that only legitimate seasons are assigned to this variable. You can pick a specific value like this:

```
Season current = Season.Summer;
```

We access a specific enumeration value through the enumeration type name and the dot operator. This is a bit more complicated than literals like `2` or `"Summer"`, had we just used `ints` or `strings`, but it is not bad.

Enumerations have much in common with integers. For example, we can use the `==` operator to check for equality:

```
Season current = Season.Summer;
if (current == Season.Summer || current == Season.Winter)
    Console.WriteLine("Happy solstice!");
else
    Console.WriteLine("Happy equinox!");
```