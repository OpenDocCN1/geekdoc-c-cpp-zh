This function also comes in an overloaded variant form, with a third argument, $length as xs:double, the length (number of items) to include in the subsequence. This variant lets you limit the length of the subsequence to a specific number of items. To return just “Paris” and “Tokyo,” try

```
fn:subsequence(("New York", "Paris", "Tokyo", "Buenos Aires"), 2, 2)
```

Here, the subsequence begins at Paris, because it is the second position in the source sequence. The subsequence then includes two items, counting the first, resulting in “Paris” and “Tokyo”.

We could continue reviewing all of the built-in functions, but there’s no need (or room) to walk through all the functions in the standard library. The bottom line is that XQuery comes with lots of useful functions, and you should get to know them by taking each one for a spin.

The XQuery processor that you use will also come with so-called extension functions, functions that are not built in to the language. While there are many built-in functions, the language’s designers consciously limited the built-in function library to providing certain core operations. This leaves many other areas for XQuery implementations to offer as extension functions. To promote interoperability of XQuery code across XQuery implementations, community groups have arisen to develop cross-platform function libraries. The EXPath community provides cross-platform function libraries for accessing the file system, sending HTTP requests, working with binary files, and performing cryptography. Despite such initiatives, there will likely always be implementation-specific extension functions that do not make it into a cross-platform standard, particularly as they relate to database indexing and system maintenance. This might seem messy, but this freedom gives XQuery implementations space in which to meet their users’ needs, innovate, and advance the field.