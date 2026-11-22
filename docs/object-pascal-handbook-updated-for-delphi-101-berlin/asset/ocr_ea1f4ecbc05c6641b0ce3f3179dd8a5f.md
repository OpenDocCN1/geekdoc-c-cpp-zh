and there is a rich set of RTL features focused on them. Here I'm only going to introduce a few.

# The TStringBuilder class

I have already mentioned in Chapter 6, that unlike other languages, Object Pascal has full support for direct string concatenation, which is actually a rather fast operation. The language RTL, however, also includes a specific class for assembling a string out of fragments of different data types, called TStringBuilder.

As a simple example of the use of the TStringBuilder class, consider the following code snippet:

```
var
  sBuilder: TStringBuilder;
  str1: string;
begin
  sBuilder := TStringBuilder.Create;
  sBuilder.Append(12);
  sBuilder.Append(' hello');
  str1 := sBuilder.ToString;
  sBuilder.Free;
end;
```

Notice that we have to create and destroy this TStringBuilder object. Another element you can notice above is that there are many different data types that you can pass as parameters to the Append function.

Other interesting methods of the TStringBuilder class include an AppendFormat (with an internal call to Format) and an AppendLine that adds the sLineBreak value. Along with Append, there is a corresponding series of Insert overloaded methods, as well as a Remove and a few Replace methods.

> **note** The TStringBuilder class has a nice interface and offers good usability. In terms of performance, though, using standard string concatenation and formatting functions can provide better results, unlike other programming languages that define immutable strings and have very bad performance in case of pure string concatenation.

# Method Chaining in StringBuilder

A very specific feature of the TStringBuilder class is that most methods are functions that return the current object they have been applied to.

This coding idiom opens up the possibility of method chaining, that is calling a method on the object returned by the previous one. Instead of writing: