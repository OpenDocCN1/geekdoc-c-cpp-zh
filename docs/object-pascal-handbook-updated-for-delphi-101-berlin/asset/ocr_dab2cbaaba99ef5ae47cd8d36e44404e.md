# Class Helpers and Inheritance

The most significant limitation of helpers is that you can have only one helper for each class at a given time. If the compiler encounters two helper classes, the second will replace the first one. There is no way to chain class helpers, that is have a class helper that further extends a class already extended with another class helper.

A partial solution to this issue comes from the fact you can introduce a class helper for a class and add a further class helper for an inherited class... but you can't directly inherit a class helper from another class helper. I don't really encourage getting into complex class helper structures, because they can really turn your code into some very convoluted code.

An example would be the TGUID record, a Windows data structure you can actually use across platforms in Object Pascal, that has a helper adding a few common capabilities:

```
type
TGUIDHelper = record helper for TGUID
class function Create(const B: TBytes): TGUID; overload; static;
class function Create(const S: string): TGUID; overload; static;
// ... more Create overloads omitted
class function NewGUID: TGUID; static;
function ToByteArray: TBytes;
function ToString: string;
end;
```

You may have noticed that TGuidHelper is a record helper rather than a class helper. Yes, records can have helpers just like classes can.

# Record Helpers for Intrinsic Types

A further extension of the record helper concepts is the ability to add methods to native (or compiler intrinsic) data types. Although the same “record helper” syntax is used, this is not applied to records but to regular data types.

> Record helpers are currently used to augment and add method-like operations to native data types, but this might as well change in the future. Today’s runtime library defines a few native helpers that might disappear in the future, preserving the way you write code that uses those helpers... but breaking compatibility in the code that defines them. That’s why you should not overuse this feature, even if it certainly very nice and handy.