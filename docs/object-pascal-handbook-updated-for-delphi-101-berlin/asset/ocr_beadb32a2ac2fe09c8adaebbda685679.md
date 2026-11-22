The declaration of a method pointer type is similar to that of a procedural type, except that it has the keywords of object at the end of the declaration:

```
type
  IntProceduralType = procedure (Num: Integer);
  TStringEventType = procedure (const s: string) of object;
```

When you have declared a method pointer, such as the one above, you can declare a variable of this type and assign to it a compatible method of any object. What's a compatible method? One that has the same parameters as those requested by the method pointer type, such as a single string parameter in the example above.

> The reference to a method of any object can be assigned to a method pointer as long as it is compatible with the method pointer type.

Now that you have a method pointer type, you can declare a variable of this type and assign a compatible method to it:

```
type
  TEEventTest = class
    public
      procedure ShowValue (const s: string);
      procedure UseMethod;
    end;
  procedure TEEventTest.ShowValue (const s: string);
  begin
    Show (s);
  end;
  procedure TEEventTest.UseMethod;
  var
    StringEvent: TStringEventType;
  begin
    StringEvent := ShowValue;
    StringEvent ('Hello');
  end;
```

Now this simple code doesn't really explain the usefulness of events, as it focused on the low-level method pointer type concept. Events are based on this technical implementation, but go beyond it by storing a method pointer in one object (say, a button) to refer to a method of a different object (say, the form with the onclick handler for the button). In most cases, also, events are implemented using properties.