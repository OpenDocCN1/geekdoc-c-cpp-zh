
## The TValue Structure

```pascal
begin
ListBox1.Items.Add('PACKAGE ' + aPackage.Name);
for aType in aPackage.GetTypes do
if aType.IsInstance then
begin
ListBox1.Items.Add(' - ' + aType.QualifiedName);
end;
end;
end;
```

Packages in Object Pascal can be used to add components to the development environment, as we've seen in Chapter 11. However, packages can also be used at runtime, deploying a main executable with a few runtime packages, rather than a single, larger executable file. If you are familiar with Windows development, packages have a role similar to DLLs (and they technically are DLLs), or even more precisely as .NET assemblies. While packages play a very important role on Windows, they are not currently supported on mobile platforms (also due to operating systems application deployment limitations, like in iOS).

The new extended RTTI not only lets you browse the internal structure of a program but it also provides specific information, including property and field values. While the TypInfo unit provided the GetPropValue function to access a generic property and retrieve a variant type with its value, the new RTTI unit uses a different structure for holding an untyped element, the TValue record.

This record can store almost any possible Object Pascal data type and does so by keeping track of the original data representation, by holding both the data and its data type. What it can do is read and write data in the given format. If you write an Integer to a TValue, you can only read an Integer from it. If you write a string, you can read back the string.

What it cannot do is convert from one format to another. So even if a TValue has an AsString and an AsInteger method, you can use the former only if the data is representing is indeed a string, the second only if you originally assigned an integer to it. For example, in this case you can use the AsInteger method and if you call the IsOrdinal method it will return True:

```pascal
var
v1: TValue;
begin
v1 := 100;
if v1.IsOrdinal then
Log (IntToStr (v1.AsInteger));
end;
```

However, you cannot use the AsString method, which would raise an invalid type-cast exception:

```pascal
var
  v1: TValue;
begin
  v1 := 100;
  Log (v1.AsString);
end;
```

If you need a string representation, though, you can use the ToString method, which has a large case statement trying to accommodate most data types:

```pascal
var
  v1: TValue;
begin
  v1 := 100;
  Log (v1.ToString);
end;
```

You can probably get a better understanding, by reading the words of Barry Kelly, a past Embarcadero R&D team member who worked on RTTI:

> TValue is the type used to marshal values to and from RTTI-based calls to methods, and reads and writes of fields and properties.
> It's somewhat like Variant but far more tuned to the Object Pascal type system; for example, instances can be stored directly, as well as sets, class references, etc. It's also more strictly typed, and doesn't do (for example) silent string to number conversions.

Now that you better understand its role, let's look at the actual capabilities of the TValue record. It has a set of higher level methods for assigning and extracting the actual values, plus a set of low-level pointer based ones. I'll concentrate on the first group. For assigning values, TValue defines several Implicit operators, allowing you to perform a direct assignment as in the code snippets above:

```pascal
class operator Implicit(const Value: string): TValue;
class operator Implicit(Value: Integer): TValue;
class operator Implicit(Value: Extended): TValue;
class operator Implicit(Value: Int64): TValue;
class operator Implicit(Value: TObject): TValue;
class operator Implicit(Value: TClass): TValue;
class operator Implicit(Value: Boolean): TValue;
```

What all these operators do is call the From generic class method:

```pascal
class function From<T>(const Value: T): TValue; static;
```

When you call these class functions you need to specify the data type and also pass a value of that type, like the following code replacing the assignment of the value 100 of the previous code snippets:

```pascal
v1 := TValue.From<Integer>(100);
```

This is a sort of universal technique for moving any data type into a TValue. Once the data has been assigned, you can use several methods to test its type:

```pascal
property Kind: TTypeKind read GetTypeKind;
function IsObject: Boolean;
function IsClass: Boolean;
function IsOrdinal: Boolean;
function IsType<T>: Boolean; overload;
function IsArray: Boolean;
```

Notice that the generic IsType can be used for almost any data type.

There are corresponding method for extracting the data, but again you can use only the method compatible with the actual data stored in the TValue, as no conversion is taking place:

```pascal
function AsObject: TObject;
function AsClass: TClass;
function AsOrdinal: Int64;
function AsType<T>: T;
function AsInteger: Integer;
function AsBoolean: Boolean;
function AsExtended: Extended;
function AsInt64: Int64;
function AsInterface: IInterface;
function AsString: string;
function AsVariant: Variant;
function AsCurrency: Currency;
```

Some of these methods double with a Try version that returns False, rather than raising an exception, in case of an incompatible data type. There are also some limited conversion methods, the most relevant of which are the generic Cast and the ToString function I’ve already used in the code:

```pascal
function Cast<T>: TValue; overload;
function ToString: string;
```

## Reading a Property with TValue

The importance of TValue lies in the fact that this is the structure used when accessing properties and field values using the extended RTTI and the rtti unit. As an actual example of the use of TValue, we can use this record type to access both a published property and a private field of a TButton object, as in the following code (part of the RttiAccess application project):

```pascal
var
  context: TRttiContext;
  aType: TRttiType;
  aProperty: TRttiProperty;
  aValue: TValue;
  aField: TRttiField;
begin
  aType := context.GetType(TButton);
  aProperty := aType.GetProperty('Text');
  aValue := aProperty.GetValue(Sender);
  Show (aValue.AsString);
  aField := aType.GetField('FDesignInfo');
  aValue := aField.GetValue(Sender);
  Show (aValue.AsInteger.ToString);
end;
```

## Invoking Methods

Not only does the new extended RTTI let you access values and fields, but it also provides a simplified way for calling methods. In this case you have to define a TValue element for each parameter of the method. There is a global Invoke function which you can call for executing a method:

```pascal
function Invoke(CodeAddress: Pointer; const Args: TArray<TValue>;
  CallingConvention: TCallConv; AResultType: PTypeInfo): TValue;
```

As a better alternative, there is a simplified Invoke overloaded method in the TRttiMethod class:

```pascal
function Invoke(Instance: TObject;
  const Args: array of TValue; overload;
```

Two examples of invoking methods using this second simplified form (one returning a value and the second requiring a parameter) are part of the rttiAccess application project and listed below:

```pascal
var
  context: TRttiContext;
  aType: TRttiType;
  aMethod: TRttiMethod;
  theValues: array of TValue;
  aValue: TValue;
begin
  aType := context.GetType(TButton);
  aMethod := aType.GetMethod('ToString');
  theValues := [];
  aValue := aMethod.Invoke(Sender, theValues);
  Show(aValue.AsString);
  aType := context.GetType(TForm1);
  aMethod := aType.GetMethod('Show');
  SetLength(theValues, 1);
  theValues[0] := aValue;
  aMethod.Invoke(Self, theValues);
end;
```

## Using Attributes

The first part of this chapter gave you a good grasp of the extended RTTI generated by the Object Pascal compiler and of the RTTI access capabilities introduced by the new rtti unit. In the second part of the chapter we can finally focus on one of the key reasons this entire architecture was introduced: the possibility to define custom attributes and extend the compiler-generated RTTI in specific ways. We'll look at this technology from a rather abstract perspective, and later focus on the reasons this is an important step forward for Object Pascal, by looking at practical examples.

## What is an Attribute?

An attribute (in Object Pascal or C# terms) or an annotation (in Java jargon) is a comment or indication that you can add to your source code, applying it to a type, a field, a method, or a property and the compiler will embed in the program. This is generally indicated with square brackets as in:

```pascal
type
  [MyAttribute]
  TMyClass = class
  ...
```

By reading this information at design time in a development tool or at run time in the final application, a program can change its behavior depending on the values it finds.

Generally attributes are not used to change the actual core capabilities of a class of objects, but rather to let these classes specify further mechanisms they can participate in. Declaring a class as serializable doesn't affect its code in any way, but lets the serialization code know that it can operate on that class and how (in case you provide further information along with the attribute, or further attributes marking the class fields or properties).

This is exactly how the original and limited RTTI was used inside Object Pascal. Properties marked as published could show up in the object inspector, be streamed to a DFM file, and be accessed at run time. Attributes open up this mechanism to become much more flexible and powerful. They are also much more complex to use and easy to misuse, as are any powerful language features. I mean, don't throw away all the good things you know about Object Oriented Programming to embrace this new model, but complement one with the other.
