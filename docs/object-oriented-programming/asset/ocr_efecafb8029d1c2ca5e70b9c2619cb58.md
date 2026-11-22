```
Monday,
Tuesday,
Wednesday,
Thursday,
Friday,
Saturday
};
enum day today = Friday;
if (today == Friday)
{
    cout << "Today is Friday " << endl;
}
return 0;
}
```

Output:

Today is Friday

In Listing 7, you use Friday in place of its number, but internally C++ uses numbers for the member so in an enumeration. For example, Sunday is given the integer value 0, Monday integer 1, and so on. However, you can specify numbers for the members of an enumeration yourself, as shown in the following code snippet:

```
enum day
{
    Sunday,
    Monday,
    Tuesday=5,
    Wednesday,
    Thursday,
    Friday,
    Saturday
};
```

In the preceding code snippet, you can see that no value is assigned to the name of days (enumeration members), except the enumeration member Tuesday. The value assigned to the enumeration member Tuesday is 5. The compiler starts assigning values to the enumeration members in increasing order, starting with 0 for Sunday. The values assigned to the members changes from Tuesday, which means that the compiler assigns values to the enumeration members after Tuesday based on the value of the enumeration Tuesday. This is the reason the compiler assigns 0 to Sunday, 1 to Monday, 5 to Tuesday, 6 to Wednesday, 7 to Thursday, 8 to Friday, and 9 to Saturday.

Let's learn about the derived datatypes in the next subsections.

# Derived Datatypes

Datatypes that are created from existing datatypes are known as derived datatypes. The following are the derived datatypes available in C++:

+   - Arrays
+   - Pointers