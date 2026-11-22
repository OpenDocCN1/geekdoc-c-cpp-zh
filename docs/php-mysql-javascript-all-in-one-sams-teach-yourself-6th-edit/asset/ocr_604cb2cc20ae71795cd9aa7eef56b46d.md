# # Understanding JSON

Although JSON, or JavaScript Object Notation, is not a part of the core JavaScript language, it is in fact a common way to structure and store information either used by or created by JavaScript-based functionality on the client side. Now is a good time to familiarize yourself with JSON (pronounced "json") and some of its uses.

JSON-encoded data is expressed as a sequence of parameter and value pairs, with each pair using a colon to separate parameter from value. These "parameter":"value" pairs are themselves separated by commas, as shown here:

```
"param1":"value1", "param2":"value2", "param3":"value3"
```

Finally, the whole sequence is enclosed between curly braces to form a JSON object; the following example creates a variable called yourJSONObjct:

```
var yourJSONObjct = {
    "param1":"value1",
    "param2":"value2",
    "param3":"value3"
}
```

Note that there is no comma after the final parameter—doing so would be a syntax error since no additional parameter follows.

JSON objects can have properties accessed directly using the usual dot notation, such as this:

```
alert(yourJSONObjct.param1); // alerts 'value1'.
```

More generally, though, JSON is a general-purpose syntax for exchanging data in a string format. It is then easy to convert the JSON object into a string by a process known as serialization; serialized data is convenient for storage or transmission around networks. You'll see some uses of serialized JSON objects as this book progresses.

One of the most common uses of JSON these days is as a data interchange format used by application programming interfaces (APIs) and other data feeds consumed by a front-end application that uses JavaScript to parse this data. This increased use of JSON in place of other data formats such as XML has come about because JSON is

+   > Easy to read for both people and computers
+   > Simple in concept, with a JSON object being nothing more than a series of "parameter":"value" pairs enclosed by curly braces
+   > Largely self-describing
+   > Fast to create and parse
+   > No special interpreters or other additional packages are necessary