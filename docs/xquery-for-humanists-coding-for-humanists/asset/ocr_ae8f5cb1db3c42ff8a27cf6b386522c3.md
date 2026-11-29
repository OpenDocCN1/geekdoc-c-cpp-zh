service or provide JSON to a JavaScript function on the client. Fortunately, you already know the core techniques for generating JSON data, which we covered in chapter seven's sections on maps and array. In this section we'll show you how to generate JSON with XQuery maps, arrays, and two methods of serialization.

To work with JSON, we need to learn about its data structure.5 The key structures in JSON are arrays and objects; they are each used to store strings, numbers, booleans like true and false, and a special value null. Let's start with arrays. JSON arrays are created by enclosing values inside a pair of square brackets and separating the values with commas. For example, we could list names in a JSON array:

```
["Mary", "John", "Scott", "Mi-Rang"]
```

You can mix different types of values in a JSON array, and you can nest arrays within other arrays. Here is an array that contains two arrays, which both contain string, number, and boolean values:

```
[
  ["Mary", 42, true],
  ["John", 34, false]
]
```

A JSON object is a set of key-value pairs; the key and value are separated by colons, and the key-value pairs are delimited by commas. Here's a way of encoding the names and enrollments of several major universities in the United States as a JSON object:

```
{
  "University of Central Florida": 63016,
  "Texas A&M University": 58515,
  "Ohio State University": 55508,
  "Vanderbilt University": 12605
}
```