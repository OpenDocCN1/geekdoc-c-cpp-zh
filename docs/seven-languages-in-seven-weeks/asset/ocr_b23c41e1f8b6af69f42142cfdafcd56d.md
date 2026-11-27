we'll execute r atPutNumber("Bob Smith", "5195551212"). That brings us to the following:

```
Map atPutNumber := method(
  self atPut(
    call evalArgAt(0) asMutable removePrefix(""") removeSuffix("""),
    call evalArgAt(1)
  )
)
```

Remember, key:value will parse as atPutNumber("key", value). In our case, the key is already a string, so we strip the leading and trailing quotes. You can see that atPutNumber simply calls atPut on the target range, which is self, stripping the quotes off the first argument. Since messages are immutable, to strip the quotes, we have to translate the message to a mutable value for it to work.

You can use the code like this:

```
s := File with("phonebook.txt") openForReading contents
phoneNumbers := doString(s)
phoneNumbers keys printIn
phoneNumbers values printIn
```

Understanding Io's syntax is trivial. You just have to know what's going on in the libraries. In this case, you see a few new libraries. The doString message evaluates our phone book as code, File is a prototype for working with files, with specifies a filename and returns a file object, openForReading opens that file and returns the file object, and contents returns the contents of that file. Taken together, this code will read the phone book and evaluate it as code.

Then, the braces define a map. Each line in the map "string1": "string2" does a map atPut("string1", "string2"), and we're left with a hash of phone numbers. So, in Io, since you can redefine anything from operators to the symbols that make up the language, you can build DSLs to your heart's content.

So, now you can begin to see how you would change Io's syntax. How would you go about dynamically changing the language's behavior? That's the topic of the next section.

# Io's method_missing

Let's review the flow of control. The behavior for what happens in a given message is all baked into Object. When you send an object a message, it will do the following:

+   1. Compute the arguments, inside out. These are just messages.
+   2. Get the name, target, and sender of the message.