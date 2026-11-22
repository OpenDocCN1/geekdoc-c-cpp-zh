# # Multiple Interfaces and Methods Aliases

Another very important features of interfaces is the ability, for a class, to implement more than one. This is demonstrated by the following the TAthlete class, which implements both the IWalker and IJumper interfaces:

```
```pascal
TAthlete = class (TInterfacedObject, IWalker, IJumper)
  private
    FJumpImpl: TJumperImpl;
  public
    constructor Create;
    destructor Destroy; override;
    function Run: string; virtual;
    function IWalker.walk: virtual;
    function IWalker.walk = walk1;
    procedure SetPos (Value: Integer);
    function GetPos: Integer;

    property Jumper: TJumperImpl
      read FJumpImpl implements IJumper;
end;
```
```

One of the interfaces is implemented directly, whereas the other is delegated to the internal FJumpImpl object, exactly as I did in the previous example.

Now we have an issue. Both the interfaces we want to implement have a walk method, with the same parameters signature, so how we to implement both of them in our class? How does the language support a method name clash, in case of multiple interfaces? The solution is to rename one of the methods, with the statement

```
```pascal
function IWalker.walk = walk1;
```
```

This declaration indicates that the class implements the walk method of the IWalker interface with a method called walk1 (instead of with a method having the same name). Finally, in the implementation of all of the methods of this class, we need to refer to the Position property of the FJumpImpl internal object.

By declaring a new implementation for the Position property, we'll end up with two positions for a single athlete, a rather odd situation. Here are a couple of examples:

```
```pascal
function TAthlete.GetPos: Integer;
begin
  Result := FJumpImpl.Position;
end;
```
```

```
```pascal
function TAthlete.Run:string;
begin
  FJumpImpl.Position := FJumpImpl.Position + 2;
  Result := IntToStr (FJumpImpl.Position) + ' : Run';
end;
```
```