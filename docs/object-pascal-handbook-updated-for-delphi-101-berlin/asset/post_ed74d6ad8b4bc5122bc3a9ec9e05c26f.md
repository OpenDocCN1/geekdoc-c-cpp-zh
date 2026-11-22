
## Using Array Properties

Properties generally let you access a single value, even if one of a complex data type. Object Pascal also defined array properties, or indexers as they are called in C#. An array property is a property with a further parameter of any data type that is used as an index or (more in general) a selector of the actual value.

Here is an example of definition of an array property that uses an Integer index and refers to an integer value:

```
private
  function GetValue(I: Integer): Integer;
  procedure SetValue(I: Integer; const Value: Integer);
public
  property value [I: Integer]: Integer read GetValue write SetValue;
```

An array property must be mapped to read and write methods that have an extra parameter representing the index... and you can use Code Completion to define the methods as for a regular property. There are many combinations of values and indexes and a few classes in the RTL make a lot of use of array properties. For example, the TStrings class defines 5 of them:

```
property Names[Index: Integer]: string read GetName;
property objects[Index: Integer]: TObject
  read GetObject write PutObject;
property Values[const Name: string]: string
  read GetValue write SetValue;
property ValueFromIndex[Index: Integer]: string
  read GetValueFromIndex write SetValueFromIndex;
property Strings[Index: Integer]: string
  read GetString write PutString;
property value [I: Integer]: Integer default;
```

While most of these array properties use the index of the string as parameter in the list, others use a string as a lookup or search value (like the values property above). The last of these definitions uses another helpful feature: it is marked with the default keyword. This is a powerful syntax helper: the name of an array property can be omitted, so that you can apply the square bracket operator directly to the object in question. So if you have an object slist of this TStrings type, both of the following statements will read the same value:

```
slist.Strings[1]
slist[1]
```

In other words, default array properties offer a way to define a custom [ ] operator for any object.

## Setting Properties by Reference

This is a rather advanced topic (and a little used feature) you should probably skip if you are not already experienced in Object Pascal. But if you are, there are chances you never heard of this capability.

At the time the Object Pascal compiler was extended to natively support Windows COM programming, it got the ability to handle “put by ref” properties (in COM jargon) or properties that can receive a reference, rather than a value.

> note “Put by ref” is the name Chris Bensen gave to this feature in his blog post introducing it: http://chrisbensen.blogspot.com/2008/04/delphi-put-by-ref-properties.html (Chris at the time was an R&D engineer for the product).

This is accomplished by using a var parameter in the setter method. Given this can lead to rather awkward scenarios, the feature (while still part of the language) is considered more of an exception than a rule, which is why it is not active by default. In other words, to enable this feature you have to ask specifically for it using a compiler directive:

```
{$VARPROPSETTER ON}
```

Without this directive, the following code won’t compile and will issue the error “E2282 Property setters cannot take var parameters”:

```
type
TMyIntegerClass = class
private
fNumber: Integer;
function GetNumber: Integer;
procedure SetNumber(var Value: Integer);
public
property Number: Integer
read GetNumber write SetNumber;
end;
```

This class is part of the varProp application project. Now what is very odd is that you can have side effects within the property setter:

```
procedure TMyIntegerClass.SetNumber(var Value: Integer);
begin
Inc(Value); // side effect
fNumber := Value;
end;
```

The other very unusual effect is that you cannot assign a constant value to the property, only a variable (which should be expected, as with any call involving a parameter passed by reference):

```
var
  mic: TMyIntegerClass;
  n: Integer;
begin
  ...
  mic.Number := 10; // Error: E2036 Variable required
  mic.Number := n;
```

While not a feature you'd regularly use, this is a rather advanced way of thinking about a property that lets you initialize or alter the value assigned to it. This can lead to extremely odd code like:

```
  n := 10;
  mic.Number := n;
  mic.Number := n;
  Show(mic.Number.ToString);
```

The two consecutive, identical assignments look rather odd, but they do produce a side effect, turning the actual number into 12. Probably the most convoluted and nonsensical way to obtain that result...

## The published Access Specifier

Along with the public, protected, and private access directives (and the less-commonly used strict private and strict protected), the Object Pascal language has another very peculiar one, called published. A published property (or field or method) is not only available at run time like a public one, but it generates extended run-time information (RTTI) that can be queried.

In a compiled language, in fact, the compiled symbols are processed by the compiler and can be used by the debugger while testing the application, but generally leave no track at runtime. In other words (at least in the early times of Object Pascal) if a class has a property called Name you can use it in your code to interact with the class, but you have no way to figure out if a class has a property matching a given string, “Name”.

> note Both the Java and the C# languages are compiled languages that take advantage of a complex virtual execution environment and for this reason they have extensive runtime information, generally called reflection. The Object Pascal language introduced reflection (also called extended RTTI) after some years, so it still has both some basic RTTI tied to the published keyword and explored in this chapter and a more comprehensive form of reflection covered in Chapter 16.

Why is this extra information about a class required? It is one of the foundations of the component model and visual programming model the Object Pascal libraries rely upon. Some of this information is used at design time in the development environment, to populate the Object Inspector with a list of properties a component provides. This isn't a hard coded list, but something generated via runtime inspection of the compiled code.

Another example, probably a little too complex to fully delve into now, is the streaming mechanism behind the creation of the FMX and DFM files and an accompanying visual form. Streaming will be introduced only in Chapter 18 because it is more part of the runtime library than of the core language.

To summarize the concept, a regular use of published keyword is important when you write components to be used by yourself or others in the development environment. Usually, the published portions of a component contains only properties, while form classes also use published fields and methods, as I'll cover later.

## Design Time Properties

We have seen earlier in this chapter that properties play an important role for the encapsulation of the data of a class. They also play a fundamental role in enabling the visual development model. In fact, you can write a component class, make it available in the development environment, create an object by adding it to a design surface, and interact with its properties with the Object Inspector. Not all properties can be used in this scenario, only those marked as published in the component class.

This is why Object Pascal programmers make a distinction between design-time properties and run-time only properties. Design-time properties are those declared in a published section of the class declaration, and can be used at design time in the IDE, and also in code. Any other property that is declared in the public section of the class is not available at design time but only in code, and it is often called run-time only.

In other words, you can see the value and change the values of published properties at design time using the Object Inspector. This is the tool that the visual programming environment provides to give access to properties. At run time, you can access any public or published property of another class in the exact same way by reading or writing its value in code.

Not all of the classes have properties. Properties are present in components and other subclasses of the TPersistent class, because properties usually can be streamed and saved to a file. A form file, in fact, is nothing but a collection of published properties of the components on the form.
