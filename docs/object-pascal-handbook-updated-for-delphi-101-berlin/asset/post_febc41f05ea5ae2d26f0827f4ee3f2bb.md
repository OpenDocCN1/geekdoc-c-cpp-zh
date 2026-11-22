
end;

The method above gets the object mapped to the given key, and uses its data. Behind the scenes, the first time a specific object is used, the property access method triggers the loading of the entire data for the TCustomer object.

## Dictionaries vs. String Lists

Over the years many Object Pascal developers, myself included, have overused the TStringList class. Not only you can use it for a plain list of strings and for a list of name/value pairs, but you can also use it to have a list objects associated with strings and search these objects. Since the introduction of generics, it is much better to use them instead of this use a favorite tool as a swiss-army knife kind of approach.

Specific and focused container classes are a much better option. For example, a generic TDictionary with a string key and an object-value will generally be better than a string list on two counts: cleaner and safer code, as there will be fewer type casts involved, and faster execution, given that dictionaries use hash tables.

To demonstrate these differences I've written a rather simple application project, called StringListVsDictionary. Its main form stores two identical lists, declared as:

```pascal
private
  slist: TStringList;
  sdict: TDictionary<string, TMyObject>;
```

The lists are filled with random but identical entries by a cycle, which repeats this code:

```pascal
slist.AddObject(aName, anObject);
sdict.Add(aName, anObject);
```

Two buttons retrieve each element of the list and does a search by name on each of them. Both methods scan the string list for the values, but the first locates the objects in the string list, while the second uses the dictionary. Notice that in the first case you need an as cast to get back the given type, while the dictionary is tied to that class already. Here is the main loop of the two methods:

```pascal
theTotal := 0;
for i := 0 to slist.Count - 1 do
begin
  aName := slist[i];
  // now search for it
  anIndex := slist.IndexOf(aName);
  // get the object
  anObject := slist.Objects[anIndex] as TMyObject;
  Inc(theTotal, anObject.Value);
end;
theTotal := 0;
for i := 0 to slist.Count - 1 do
begin
  aName := slist[i];
  // get the object
  anObject := sdict.Items[aName];
  Inc(theTotal, anObject.Value);
end;
```

I don't want to access the strings in sequence, but figure out how much time it takes to search in the sorted string list (which does a binary search) compared to the hashed keys of the dictionary. Not surprisingly the dictionary is faster, here are numbers in milliseconds for a test:

```
Total: 99493811
StringList: 2839
Total: 99493811
Dictionary: 686
```

The result is the same, given the initial values were identical, but the time is quite different, with the dictionary taking about one fourth of the time for a million entries.

## Generic Interfaces

In the section “Sorting a TList<T>” you might have noticed the rather strange use of a predefined interface, which had a generic declaration. It is worth looking into this technique in detail, as it opens up significant opportunities.

The first technical element to notice is that it is perfectly legal to define a generic interface, as I’ve done in the GenericInterface application project:

```pascal
type
  IGetValue<T> = interface
    function GetValue: T;
    procedure SetValue(value: T);
  end;
```

> This is the generic version of the IGetValue interface of the IntfConstraints application project, covered in the earlier section “Interface Constraints” of this chapter. In that case the interface had an Integer value, now it has a generic one.

Notice that differently from a standard interface, in case of a generic interface you don't need to specify a GUID to be used as Interface ID (or IID). The compiler will generate an IID for you for each instance of the generic interface, even if implicitly declared. In fact, you don't have to create a specific instance of the generic interface to implement it, but can define a generic class that implements the generic interface:

```pascal
type
  TGetValue<T> = class(TInterfacedObject, IGetValue<T>)
  private
    fValue: T;
  public
    constructor Create(Value: T);
    destructor Destroy; override;
    function GetValue: T;
    procedure SetValue(Value: T);
  end;
```

While the constructor assigns the initial value of the object, the destructor's only purpose is to log that an object was destroyed. We can create an instance of this generic class (thus generating a specific instance of the interface type behind the scenes) by writing:

```pascal
procedure TFormGenericInterface.btnValueClick(
  Sender: TObject);
var
  aval: TGetValue<string>;
begin
  aval := TGetValue<string>.Create(Caption);
  try
    Show('TGetValue value: ' + aval.GetValue);
  finally
    aval.Free;
  end;
end;
```

An alternative approach, as we saw in the past for the IntfConstraints application project, is to use an interface variable of the corresponding type, making the specific interface type definition explicit (and not implicit as in the previous code snippet):

```pascal
procedure TFormGenericInterface.btnValueClick(
  Sender: TObject);
var
  aval: IGetValue<string>;
begin
  aval := TGetValue<string>.Create(Caption);
  Show('TGetValue value: ' + aval.GetValue);
  // freed automatically, as it is reference counted
end;
```

Of course, we can also define a specific class that implements the generic interface, as in the following scenario (from the GenericInterface application project):

```pascal
type
  TButtonValue = class(TButton, IGetValue<Integer>)
  public
    function GetValue: Integer;
    procedure SetValue(Value: Integer);
    class function MakeTButtonValue(Owner: TComponent; Parent: TWinControl): TButtonValue;
  end;
```

Notice that while the TGetValue<> generic class implements the generic IGetValue<> interface, the TButtonValue specific class implements the IGetValue<Integer> specific interface. Specifically, as in a previous example, the interface is remapped to the Left property of the control:

```pascal
function TButtonValue.GetValue: Integer;
begin
  Result := Left;
end;
```

In the class above, the MakeTButtonValue class function is a ready-to-use method to create an object of the class. This method is used by the third button of the main form, as follows:

```pascal
procedure TFormGenericInterface.btnValueButtonClick(
  Sender: TObject);
var
  iVal: IGetValue<Integer>;
begin
  iVal := TButtonValue.MakeTButtonValue(self, ScrollBox1);
  Show('Button value: ' + IntToStr(iVal.GetValue));
end;
```

Although it is totally unrelated to generic classes, here is the implementation of the MakeTButtonValue class function:

```pascal
class function TButtonValue.MakeTButtonValue(
  Owner: TComponent; Parent: TWinControl): TButtonValue;
begin
  Result := TButtonValue.Create(Owner);
  Result.Parent := Parent;
  Result.SetBounds(Random(Parent.Width),
    Random(Parent.Height), Result.Width, Result.Height);
  Result.Text := 'btn' +
end;
```

## Predefined Generic Interfaces

Now that we have explored how to define generic interfaces and combine them with the use of generic and specific classes, we can get back to having a second look at the Generics.defaults unit. This unit defines two generic comparison interfaces:

- IComparer<T> has a Compare method
- IEqualityComparer<T> has Equals and GetHashCode methods

These classes are implemented by some generic and specific classes, listed below (with no implementation details):

```pascal
type
  TComparer<T> = class(TInterfacedObject, IComparer<T>);
  IEqualityComparer<T> = class(TInterfacedObject, IEqualityComparer<T>);
  TCustomComparer<T> = class(TSingletonImplementation, IComparer<T>, IEqualityComparer<T>);
  TStringComparer = class(TCustomComparer<string>);
```

In the listing above you can see that the base class used by the generic implementations of the interfaces is either the classic reference-counted `TInterfacedObject` class or the new `TSingletonImplementation` class. This is an oddly named class that provides a basic implementation of `TInterface` with no reference counting.

**note** The term singleton is generally used to define a class of which you can create only one instance, and not one with no reference counting. I consider this quite a misnomer.

As we have already seen in the “Sorting a TList<T>” section earlier in this chapter, these comparison classes are used by the generic containers. To make things more complicated, though, the Generics.defaults unit relies quite heavily on anonymous methods, so you should probably look at it only after reading the next chapter.

## Smart Pointers in Object Pascal

When approaching generics, you might get the wrong first impression that this language construct is mostly used for collections. While this is the simplest case for using generic classes, and very often the first example in books and docs, generics are useful well beyond the realm of collection (or container) classes. In the last example of this chapter I’m going to show you a non-collection generic type, that is the definition of a smart pointer.

If you come from an Object Pascal background, you might not have heard of smart pointers, an idea that comes from the C++ language. In C++ you can have pointers to objects, for which you have to manage memory directly and manually, and local object variables that are managed automatically but have many other limitations (including the lack of polymorphism). The idea of a smart pointer is to use a locally
