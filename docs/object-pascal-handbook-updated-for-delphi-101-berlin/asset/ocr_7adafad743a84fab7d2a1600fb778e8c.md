```
```
TMyDateComparer = class (TAnyDateComparer)
function Compare(
  const Left, Right: TDate): Integer; override;
end;
```
```

note Having the two separate declarations might help reduce the generated code where you are reusing the base TAnyDateComparer type in the same unit.

You can find the actual implementation of the Compare function in the source code, as that's not the key point I want to stress here. Keep in mind, though, that even if you sort the list its IndexOf method won't take advantage of it (unlike the TStringList class).

# # Sorting with an Anonymous Method

The sorting code presented in the previous section looks quite complicated and it really is. It would be much easier and cleaner to pass the sorting function to the Sort method directly. In the past this was generally achieved by passing a function pointer. In Object Pascal this can be done by passing an anonymous method (a kind of method pointer, with several extra features, covered in detail in the next chapter).

note I suggest you have a look at this section even if you don't know much about anonymous methods, and then read it again after going through the next chapter.

The IComparer<T> parameter of the Sort method of the TList<T> class, in fact, can be used by calling the Construct method of TComparer<T>, passing an anonymous method as a parameter defined as:

```
```
type
  TComparison<T> = reference to function(
    const Left, Right: T): Integer;
```
```

In practice you can write a type-compatible function and pass it as parameter:

```
```
function doCompare (const Left, Right: TDate): Integer;
var
  ldate, rdate: TDateTime;
begin
  ldate := EncodeDate(Left.Year, Left.Month, Left.Day);
  rdate := EncodeDate(Right.Year, Right.Month, Right.Day);
  if ldate = rdate then
    Result := 0
  else if ldate < rdate then
    Result := -1
  else
    Result := 1;
```
```