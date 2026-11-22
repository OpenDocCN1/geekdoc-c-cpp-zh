Notice that differently from a standard interface, in case of a generic interface you don't need to specify a GUID to be used as Interface ID (or IID). The compiler will generate an IID for you for each instance of the generic interface, even if implicitly declared. In fact, you don't have to create a specific instance of the generic interface to implement it, but can define a generic class that implements the generic interface:

```
```pascal
type
  TGetValue<T> = class (TInterfacedObject, IGetValue<T>)
  private
    fValue: T;
  public
    constructor Create (Value: T);
    destructor Destroy; override;
    function GetValue: T;
    procedure SetValue (Value: T);
  end;
```
```

While the constructor assigns the initial value of the object, the destructor's only purpose is to log that an object was destroyed. We can create an instance of this generic class (thus generating a specific instance of the interface type behind the scenes) by writing:

```
```pascal
procedure TFormGenericInterface.btnValueClick(
  Sender: TObject);
var
  aval: TGetValue<string>;
begin
  aval := TGetValue<string>.Create (Caption);
  try
    Show ('TGetValue value: ' + aval.getValue);
  finally
    aval.Free;
  end;
end;
```
```

An alternative approach, as we saw in the past for the IntfConstraint application project, is to use an interface variable of the corresponding type, making the specific interface type definition explicit (and not implicit as in the previous code snippet):

```
```pascal
procedure TFormGenericInterface.btnValueClick(
  Sender: TObject);
var
  aval: IGetValue<string>;
begin
  aval := TGetValue<string>.Create (Caption);
  Show ('TGetValue value: ' + aval.GetValue);
  // freed automatically, as it is reference counted
end;
```
```

Of course, we can also define a specific class that implements the generic interface, as in the following scenario (from the GenericInterface application project):