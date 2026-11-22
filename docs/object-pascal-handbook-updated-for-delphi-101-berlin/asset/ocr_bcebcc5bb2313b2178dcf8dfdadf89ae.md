# Dynamic Type Checking

Dynamic casting operations between types in general, and class types in particular is another possible source of pitfalls. Particularly if you don't use the `is` and `as` operators and simply do _hard_ casts. Every direct typecast is, in fact, a potential source of error (unless it follows an `is` check).

Typecasting from object to pointers, to and from class references, from objects to interfaces, to and from strings is potentially very dangerous, but in some special circumstances hard to avoid. For example, you might want to save the object reference in the `Tag` property of a component. Another case is, when you save objects in a list of pointers, an old-fashioned `TList` (rather than a type-safe generic list, covered in the next chapter). This is a quite stupid example:

```
procedure TForm1.btnCastClick(Sender: TObject);
var
  list: TList;
begin
  list := TList.Create;
  try
    list.Add(Pointer(Sender));
    list.Add(Pointer(23422));
    // direct cast
    TButton(list[0]).Caption := 'ouch';
    TButton(list[1]).Caption := 'ouch';
  finally
    list.Free;
  end;
end;
```

Running this code will generally cause an access violation.

> note I wrote _generally_ because when you access memory at random you never know the actual effect. At times programs simply overwrite memory without causing an immediate error... but you'll have a hard time later on figuring out why some other data got corrupted.

You should avoid similar situations whenever possible, but if you happen to have no alternative what can you do to fix this code? The natural approach would be to use either an `as` safe cast or an `is` type check, like in the following snippets:

```
// as cast
(TObject(list[0] as TButton).Caption := 'ouch';
(TObject(list[1] as TButton).Caption := 'ouch';
// is cast
if TObject(list[0]) is TButton then
  TButton(list[0]).Caption := 'ouch';
if TObject(list[1]) is TButton then
  TButton(list[1]).Caption := 'ouch';
```