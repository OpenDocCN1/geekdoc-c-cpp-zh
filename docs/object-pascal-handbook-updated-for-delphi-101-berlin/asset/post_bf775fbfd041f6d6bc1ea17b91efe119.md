
## More Methods of the TObject Class

There are other methods of the TObject class you can apply to any object (and also to any class or class reference, because they are class methods). Here is a partial list, with a short description:

- ClassName returns a string with the name of the class, for display.
- ClassNameIs checks the class name against a value.
- ClassParent returns a class reference to the parent class of the current class or object’s class. You can navigate from ClassParent to ClassParent, until you reach the TObject class itself, in which this method returns nil.
- ClassInfo returns a pointer to the internal, low-level Run Time Type Information (RTTI) of the class. This was used in the early days of the TypInfo unit, but it is now replaced by the capabilities of the RTTI unit, as covered in Chapter 16. Internally, this is still how the class RTTI is fetched.
- ClassType returns a reference to the object’s class (this cannot be applied directly to a class, only to an object).
- InheritsFrom tests whether the class inherits (directly or indirectly) from a given base class (this is very similar to the is operator, and actually how the is operator is ultimately implemented).
- InstanceSize returns the size of the object’s data in bytes. This is a sum of the fields, plus some extra special reserved bytes (including for example the class reference). Notice, one more thing, this is the instance size, while the reference to an instance is only as long as a pointer (4 or 8 bytes, depending on the platform).
- UnitName returns the name of the unit in which the class is defined, which could be useful for describing a class. The class name, in fact, is not unique in the system. As we saw in the last chapter, only the qualified class name (made of the unit name and the class name, separated by a dot) is unique in an application.
- qualifiedClassName returns this combination of unit and class name, a value that is indeed unique in a running system.

These methods of TObject are available for objects of every class, since TObject is the common ancestor class of every class. Here is how we can use these methods to access class information:

```
procedure TSenderForm.ShowSender(Sender: TObject);
begin
  Memo1.Lines.Add ('Class Name: ' +
    Sender.ClassName);
  if Sender.ClassParent <> nil then
    Memo1.Lines.Add ('Parent Class: ' +
      Sender.ClassParent.ClassName);
  Memo1.Lines.Add ('Instance Size: ' +
    IntToStr(Sender.InstanceSize));
```

The code checks to see whether the ClassParent is nil in case you are actually using an instance of the TObject type, which has no base type. You can use other methods to perform tests. For example, you can check whether the Sender object is of a specific type with the following code:

```
if Sender.ClassType = TButton then ...
```

You can also check if the Sender parameter corresponds to a given object, with this test:

```
if Sender = Button1 then...
```

Instead of checking for a particular class or object, you'll generally need to test the type compatibility of an object with a given class; that is, you'll need to check whether the class of the object is a given class or one of its subclasses. This lets you know whether you can operate on the object with the methods defined for the class. This test can be accomplished using the InheritsFrom method, which is also called when you use the is operator. The following two tests are equivalent:

```
if Sender.InheritsFrom(TButton) then ...
if Sender is TButton then ...
```

## Showing Class Information

Once you have a class reference, you can add to its description (or display information) a list of all its base classes. In the following code snippet the base classes of MyClass are added to a ListBox control:

```
ListParent.Items.Clear;
while MyClass.ClassParent <> nil do
begin
  MyClass := MyClass.ClassParent;
  ListParent.Items.Add(MyClass.ClassName);
end;
```

You'll notice that we use a class reference at the heart of the while loop, which tests for the absence of a parent class (in which case the current class is TObject). Alternatively, we could have written the while statement in either of the following ways:

```
while not MyClass.ClassNameIs('TObject') do... // slow, error prone
while MyClass <> TObject do... // fast, and readable
```

## TObject's Virtual Methods

While the structure of the TObject class has remained quite stable since the early days of the Object Pascal language, at one point it saw the addition of three extremely useful virtual methods. These are methods can be called on any object, like any other TObject method, but the relevance is that these are methods you are supposed to override and redefine in your own classes.

> **note** If you've used the .NET framework you'll immediately recognize these methods are part of the System.Object class of the C# base class library. Similar methods are used for the base classes available in Java, are commonly used in JavaScript, and in other languages. The origin of some of them, like that of ToString, can be traced back to Smalltalk, which is considered the first OOP language.

### The ToString Method

The ToString virtual function is a placeholder for returning the textual representation (a description or even a serialization) of a given object. The default implementation of the method in the TObject class returns the class name:

```
function TObject.ToString: string;
begin
  Result := ClassName;
end;
```

Of course, this is far from useful. In theory, each class should provide a way to describe itself to a user, for example when an object is added to a visual list. Some of the classes in the run time library override the ToString virtual function, like TStringBuilder, TStringWriter, and the Exception class, to return the messages in a list of exceptions (as covered in the section "The InnerException Mechanism" of Chapter 9).

Having a standard way to return the string representation of any object is quite an interesting idea, and I recommend you to take advantage of this core feature of the TObject class, treating it like a language feature.

> **note** Notice that the ToString method "semantically overloads" the "parse token String" or toString symbol defined in the Classes unit. For this reason you'll often see that symbol referenced as Classes.ToString.

### The Equals Method

The Equals virtual function is a placeholder for checking if two objects have the same logical value, a different operation than checking if two variables refer to the same object in memory, something you can achieve with the = operator. However, and this is really confusing, the default implementation does exactly that, for the lack of a better way:

```
function TObject.Equals(obj: TObject): Boolean;
begin
  Result := obj = Self;
end;
```

An example of the use of this method (with a proper override) is in the TStrings class, in which the Equals method compares the number of strings in the list and the content of the actual strings one by one.

A section of the library in which this technique is significantly used is generics support, in particular in the Generics.default and Generics.collections units. In general it is important for a library or framework to define the concept of object “value equivalence” separately from object identity. Having a standard mechanism for comparing objects “by value” is a big advantage.

### The GetHashCode Method

The GetHashCode virtual function is another placeholder borrowed from the .NET framework to let each class calculate the hash code for its objects. The default code returns a seemingly random value, the address of the object itself:

```
function TObject.GetHashCode: Integer;
begin
  Result := Integer(Self);
end;
```

> **note** With the address of the objects being created generally taken from a limited set of heap areas, the distribution of these numbers is not even, and this can adversely affect a hashing algorithm. It is highly recommended to customize this method creating a hash based on logical values with a good hash distribution based on the data inside the object, rather than its address. Dictionaries and other data structures rely on hash values, improving the hash distribution can lead to significantly better performance.

The GetHashCode virtual function is used by some collection classes that support hash tables and as a way to optimize some code, like TDictionary<T>.
