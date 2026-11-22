Notice how the enumerator constructor keeps a reference to the actual object it is enumerating (object that is passed as parameter using self) and sets the initial position to the very beginning:

```
function TNumbersRange.GetEnumerator: TNumbersRangeEnum;
begin
  Result := TNumbersRangeEnum.Create (self);
end;
```

```
constructor TNumbersRange.TNumbersRangeEnum.
  Create (ARange: TNumbersRange);
begin
  Inherited Create;
  fRange := ARange;
  nPos := fRange.nStart - 1;
end;
```

note Why does the constructor set the initial value to the first value minus 1, rather than the first value, as expected? It turns out the compiler generated code for the for in loop corresponds to creating the enumerator and executing the code while Next do use Current. The test is performed before getting the first value, as the list may have no value. This implies that Next is called before the first element is used. Rather than implementing this with more complex logic, I've simply set the initial value to one before the first so the first time Next is called the enumerator is positioned on the first value.

Finally, the enumerator methods provide access to the data and a way to move to the next value in the list (or the next element within the range):

```
function TNumbersRange.TNumbersRangeEnum.
  GetCurrent: Integer;
begin
  Result := nPos;
end;
```

```
function TNumbersRange.TNumbersRangeEnum.
  MoveNext: Boolean;
begin
  Inc (nPos);
  Result := nPos <= fRange.nEnd;
end;
```

As you can see in the code above the Next method serves two different purposes, moving to the following element of the list and checking if the enumerator has reached the end, in which case the method returns false.

After all this work, you can now use the for .. in loop to iterate through the values of the range object:

```
var
  ARange: TNumbersRange;
  I: Integer;
begin
```