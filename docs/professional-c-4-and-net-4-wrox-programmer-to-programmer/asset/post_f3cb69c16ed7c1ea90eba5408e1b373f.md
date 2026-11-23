
The only other casing scheme that you are advised to use is camel casing. Camel casing is similar to Pascal casing, except that the first letter of the first word in the name is not capitalized: employeeSalary, confirmationDialog, plainTextEncoding. Following are three situations in which you are advised to use camel casing:

- For names of all private member fields in types:
  ```csharp
  public int subscriberId;
  ```

  Note, however, that often it is conventional to prefix names of member fields with an underscore:
  ```csharp
  public int _subscriberId;
  ```

- For names of all parameters passed to methods:
  ```csharp
  public void RecordSale(string salesmanName, int quantity);
  ```

- To distinguish items that would otherwise have the same name. A common example is when a property wraps around a field:
  ```csharp
  private string employeeName;
  
  public string EmployeeName
  {
      get
      {
          return employeeName;
      }
  }
  ```

If you are doing this, you should always use camel casing for the private member and Pascal casing for the public or protected member, so that other classes that use your code see only names in Pascal case (except for parameter names).

You should also be wary about case sensitivity. C# is case-sensitive, so it is syntactically correct for names in C# to differ only by the case, as in the previous examples. However, you should bear in mind that your assemblies might at some point be called from Visual Basic .NET applications — and Visual Basic .NET is not case-sensitive. Hence, if you do use names that differ only by case, it is important to do so only in situations in which both names will never be seen outside your assembly. (The previous example qualifies as okay because camel case is used with the name that is attached to a private variable.) Otherwise, you may prevent other code written in Visual Basic .NET from being able to use your assembly correctly.

## Name Styles

You should be consistent about your style of names. For example, if one of the methods in a class is called ShowConfirmationDialog(), then you should not give another method a name such as ShowDialogWarning() or WarningDialogShow(). The other method should be called ShowWarningDialog().

## Namespace Names

Namespace names are particularly important to design carefully to avoid risk of ending up with the same name for one of your namespaces as someone else's. Remember, namespace names are the only way that .NET distinguishes names of objects in shared assemblies. So, if you use the same namespace name for your software package as another package, and both packages get installed on the same computer, there are going to be problems. Because of this, it's almost always a good idea to create a top-level namespace with the name of your company and then nest successive namespaces that narrow down the technology, group, or department you are working in or the name of the package your classes are intended for.

Microsoft recommends namespace names that begin with <CompanyName>.<TechnologyName> as in these two examples:

- ExamplesOfDestructionCorp.RayGunControllers
- WeaponOfDestructionCorp.Viruses

## Names and Keywords

It is important that the names do not clash with any keywords. In fact, if you attempt to name an item in your code with a word that happens to be a C# keyword, you’ll almost certainly get a syntax error because the compiler will assume that the name refers to a statement. However, because of the possibility that your classes will be accessed by code written in other languages, it is also important that you don’t use names that are keywords in other .NET languages. Generally speaking, C++ keywords are similar to C# keywords, so confusion with C++ is unlikely, and those commonly encountered keywords that are unique to Visual C++ tend to start with two underscore characters. As with C++, C# keywords are spelled in lowercase, so if you hold the convention of naming your public classes and members with Pascal-style names, they will always have at least one uppercase letter in their names, and there will be no risk of clashes with C++ keywords. However, you are more likely to have problems with Visual Basic .NET, which has many more keywords than C# does, and being non-case-sensitive means that you cannot rely on Pascal-style names for your classes and methods.

The following table lists the keywords and standard function calls in Visual Basic .NET, which you should avoid, if possible, in whatever case combination, for your public C# classes.

| Abs | Do | Loc | RGB |
| --- | --- | --- | --- |
| Add | Double | Local | Right |
| AddHandler | Each | Lock | RmDir |
| AddressOf | Else | LOF | Rnd |
| Alias | ElseIf | Log | RTrim |
| And | Empty | Long | SaveSettings |
| Ansi | End | Loop | Second |
| AppActivate | Enum | LTrim | Seek |
| Append | EOF | Me | Select |
| As | Erase | Mid | SetAttr |
| Asc | Err | Minute | SetException |
| Assembly | Error | MIRR | Shared |
| Atan | Event | MkDir | Shell |
| Auto | Exit | Module | Short |
| Beep | Exp | Month | Sign |
| Binary | Explicit | MustInherit | Sin |
| BitAnd | ExternalSource | MustOverride | Single |
| BitNot | False | MyBase | Sln |
| BitOr | FileAttr | MyClass | Space |
| BitXor | FileCopy | Namespace | Spc |
| Boolean | FileDateTime | New | Split |
| ByRef | FileLen | Next | Sqrt |
| Byte | Filter | Not | Static |
| ByVal | Finally | Nothing | Step |
| Call | Fix | NotInheritable | Stop |
| Case | For | NotOverridable | Str |
| Catch | Format | Now | StrComp |
| CBool | FreeFile | NPer | StrConv |
| CByte | Friend | NPV | Strict |
| CDate | Function | Null | String |
| CDbl | FV | Object | Structure |
| CDec | Get | Oct | Sub |
| CDir | GetAllSettings | Off | Switch |
| ChDrive | GetAttr | On | SYD |
| Choose | GetException | Open | SyncLock |
| Chr | GetObject | Option | Tab |
| CInt | GetSetting | Optional | Tan |
| Class | GetType | Or | Text |
| Clear | GoTo | Overloads | Then |
| Clng | Handles | Overridable | Throw |
| Close | Hex | Overrides | TimeOfDay |
| Collection | Hour | ParamArray | Timer |
| Command | If | Pmt | TimeSerial |
| Compare | If | Pmt | TimeValue |
| Const | Implements | Preserve | To |
| Const | Imports | Preserve | To |
| Cos | Imports | Print | Today |
| CreateObject | In | Private | Trim |
| CShort | Inherits | Property | Try |
| CSng | Input | Public | TypeName |
| CStr | InStr | Put | TypeOf |
| CurDir | Int | PV | UBound |
| Date | Integer | QBColor | UCase |
| DateAdd | Interface | Raise | Unicode |
| DateDiff | IPmt | RaiseEvent | Unlock |
| DatePart | IRR | Randomize | Until |
| DateSerial | Is | Rate | Val |
| DateValue | IsArray | Read | Weekday |
| Day | IsDate | ReadOnly | While |
| DDB | IsDbNull | ReDim | Width |
| Decimal | IsNumeric | Remove | With |
| Declare | Item | RemoveHandler | WithEvents |
| Default | Kill | Rename | Write |
| Delegate | LCase | Replace | WriteOnly |
| DeleteSetting | Left | Reset | Xor |
| Dim | Lib | Resume | Year |

## Use of Properties and Methods

One area that can cause confusion in a class is whether a particular quantity should be represented by a property or a method. The rules here are not hard and fast, but in general, you ought to use a property if something really should look and feel like a variable. (If you’re not sure what a property is, see Chapter 3.) This means, among other things, that:

- Client code should be able to read its value. Write-only properties are not recommended, so, for example, using a `SetPassword()` method, not a write-only `Password` property.

- Reading the value should not take too long. The fact that something is a property usually suggests that reading it will be relatively quick.

- Reading the value should not have any observable and unexpected side effect. Further, setting the value of a property should not have any side effect that is not directly related to the property. Setting the width of a dialog box has the obvious effect of changing the appearance of the dialog box on the screen. That’s fine, because that’s obviously related to the property in question.

- It should be possible to set properties in any order. In particular, it is not good practice when setting a property to throw an exception because another related property has not yet been set. For example, to use a class that accesses a database, you need to set `ConnectionString`, `Username`, and `Password`, then call the `Open` method. The class should make sure the class is implemented so that the user really can set them in any order.

- Successive reads of a property should give the same result. If the value of a property is likely to change unpredictably, you should code it as a method instead. `Speed`, in a class that monitors the motion of an automobile, is not a good candidate for a property. Use a `GetSpeed()` method here; but `Weight` and `EngineSize` are good candidates for properties because they will not change for a given object.

If the item you are coding satisfies all the preceding criteria, it is probably a good candidate for a property. Otherwise, you should use a method.

## Use of Fields

The guidelines are pretty simple here. Fields should almost always be private, except that in some cases it may be acceptable for constant or read-only fields to be public. The reason is that if you make a field public, you may hinder your ability to extend or modify the class in the future.

The previous guidelines should give you a formulation of good practices, and you should also use them in conjunction with a good object-oriented programming style.

A final helpful note to keep in mind is that Microsoft has been fairly careful about being consistent and has followed its own guidelines when writing the .NET base classes. So a very good way to get an intuitive feel for the conventions to follow when writing .NET code is to simply look at the base classes — see how classes, members, and namespaces are named, and how the class hierarchy works. Consistency between the base classes and your classes will help in readability and maintainability.

## SUMMARY

This chapter examined some of the basic syntax of C#, covering the areas needed to write simple C# programs. We covered a lot of ground, but much of it will be instantly recognizable to developers who are familiar with any C-style language (or even JavaScript).

You have seen that although C# syntax is similar to C++ and Java syntax, there are many minor differences. You have also seen that in many areas this syntax is combined with facilities to write code very quickly, for example high-quality string handling facilities. C# also has a strongly defined type system, based on a distinction between value and reference types. Chapters 3 and 4 cover the C# object-oriented programming features.
