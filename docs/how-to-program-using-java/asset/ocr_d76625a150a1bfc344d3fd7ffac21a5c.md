To keep things simple, we'll just use simple words for the rest of this chapter; the details of how Java refers to these things can come later.

Let's look again at the attributes of a person and add in the type of value for each. A good name for this object type would be, unsurprisingly, Person. The precise list of attributes for a Person object type would probably depend on the purpose of the program that was going to use it, but some common ones would be:

| Person |
| :- |
| Attribute | Type |
| Name | String |
| Gender | Character (either 'M' or 'F') |
| Age | Integer |
| Date of Birth | String |
| Height | Floating-point (in metres) |
| Weight | Floating-point (in kilograms) |
| Address | String |

This is far from a complete list; you can probably think of some more attributes to add. Whatever attributes are added each can have only one value of one fixed type. Sometimes, as in Gender here, the value can be only one of a few from the type. In most cases it can be any value.

Look again at the type of the “Date of Birth” attribute in the Person object. At the moment this proposes that the date is stored as a string of characters. It is indeed possible to use a string like this to store a date, and there are many possible formats that might be used. The format that would be preferred would depend on factors such as how and where the date was to be displayed or the conventions of the country where the program would be used. Examples might be:

```
2nd January 2004
2-1-04
2/1/2004
1/2/2004
```

which could all correspond to the same actual date.

The scheme of storing a date as a string would work if the only operation ever required on a date were to print it out and if all the people who would see this would have the same understanding of the format. Complications would quickly arise if the date were to be processed in some way or needed to be printed out in a different format. Even simple tasks such as finding the next date or a person’s twenty-first birthday would be extremely difficult if the date were available only as a string.

For anything but the simplest problems the string representation for dates would be far too inadequate. Something much more powerful is needed. The solution to this problem is quite simple: the “Date of Birth” attribute of Person is in fact an object, one that can represent dates. An object’s attributes may themselves be objects.

Let’s consider what the attributes of a Date object type should be. The simplest scheme is to have three integers as attributes; one each for day, month,