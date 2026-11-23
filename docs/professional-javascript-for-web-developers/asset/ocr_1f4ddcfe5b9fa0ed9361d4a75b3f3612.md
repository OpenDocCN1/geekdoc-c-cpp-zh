```
var book = {
    "*title*": "Professional JavaScript",
    "authors": [
        "Nicholas C. Zakas"
    ],
    edition: 3,
    year: 2011
};
```

```
var jsonText = JSON.stringify(book, null, 4);
```

JSONStringifyExample03.htm

The string stored in jsonText is:

```
{
    "*title*": "Professional JavaScript",
    "authors": [
        "Nicholas C. Zakas"
    ],
    "edition": 3,
    "year": 2011
}
```

You may have noticed that JSON.stringify() also inserts new lines into the JSON string for easier reading. This happens for all valid indentation argument values. (Indentation without new lines isn't very useful.) The maximum numeric indentation value is 10; passing in a value larger than 10 automatically sets the value to 10.

If the indentation argument is a string instead of a number, then the string is used as the indentation character for the JSON string instead of a space. Using a string, you can set the indentation character to be a tab or something completely arbitrary like two dashes:

```
var jsonText = JSON.stringify(book, null, " -- ");
```

The jsonText value then becomes:

```
{
    "--*title*": "Professional JavaScript",
    "--"authors": [
    "--"--"Nicholas C. Zakas"
    "--],
    "--"edition": 3,
    "--"year": 2011
}
```

There is a ten-character limit on the indentation string to use. If a string longer than ten characters is used, then it is truncated to the first ten characters.

# The toJSON() Method

Sometimes objects need custom JSON serialization above and beyond what JSON.stringify() can do. In those cases, you can add a toJSON() method to the object and have it return the