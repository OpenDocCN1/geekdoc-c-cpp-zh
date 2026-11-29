```
// The comment field is optional,
// so it gets treated as a property.
__property String* get_Comment(void)
{
    return _Comment;
}

__property void set_Comment(String *Value)
{
    _Comment = Value;
}

// Accessors for the mandatory fields.
__property String* get_Date(void)
{
    return _Date;
}

__property String* get_Author(void)
{
    return _Author;
}

__property String* get_Purpose(void)
{
    return _Purpose;
}
};
```

As you can see, the code is relatively simple. However, you need to know about a few nuances of attribute construction. Notice that only three of the properties—Date, Author, and Purpose—appear in the constructor. These three properties represent the required entries for using the attribute. The Comment property is separate and is therefore optional.

Because Comment is optional, you need to provide it with both a get and a set property, as shown in the listing. You could add anything here that you wanted such as range checking. The main thing that the 'get' and 'set' routines have to provide is some means of storing the data provided by the user as part of the custom attribute.

The final task is providing accessors for the three mandatory properties. The assembly will still contain the data if you don't provide an accessor, but you won't be able to read it from within your code. In short, the data will become lost within the assembly, never to see the light of day.

# Viewing the Metadata