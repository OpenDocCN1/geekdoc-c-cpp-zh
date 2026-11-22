the compiler would have shown an error message, indicating the given record structure hasn't got a Name field.

In general, we can say that since the with statement introduces new identifiers in the current scope, we might hide existing identifiers, or wrongfully access another identifier in the same scope. This is a good reason for discouraging the use of the with statement. Even more you should avoid using multiple with statements, such as:

```
| with MyRecord1, MyDate1 do ...
```

The code following this would probably be highly unreadable, because for each field used in the block you would need to think about which record it refers to.

# Records with Methods

In Object Pascal records are more powerful than in the original Pascal language or than structs are in the C language. Records, in fact, can have procedure and functions (called methods) associated with them. They can even redefine the language operators in custom ways (a feature called operator overloading), as you'll see in the next section.

A record with methods is somewhat similar to a class, as we'll find out later, with the most important difference being the way these two structures manage memory. Records in Object Pascal have two fundamental features of modern programming languages:

+   • Methods, which are functions and procedures connected with the record data structure and having direct access to the record fields. In other words, methods are function and procedures declared (or having a forward declaration) within the record type definition.

+   • Encapsulation, which is the ability to hide direct access to some of the fields (or methods) of a data structure from the rest of the code. You can obtain encapsulation using the private access specifier, while fields and methods visible to the outside are marked as public. The default access specifier for a record is public.

Now that you have the core concepts around extended records, let's look at the definition of a sample record, taken from the RecordMethods application project:

```
type MyRecord = record private
```