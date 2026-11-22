Consider this method (part of the ExceptFinally application project), which performs some time-consuming operations and shows in the form caption its status:

```
procedure TForm1.btnWrongClick(Sender: TObject);
var
  I, J: Integer;
begin
  Caption := 'Calculating';
  J := 0;
  // long (and wrong) computation...
  for I := 1000 downto 0 do
    J := J + J div I;
  Caption := 'Finished';
  Show ('Total: ' + J.ToString);
end;
```

Because there is an error in the algorithm (as the variable I can reach a value of 0 and is also used in a division), the program will break, but it won't reset the form caption. This is what a try-finally block is for:

```
procedure TForm1.btnTryFinallyClick(Sender: TObject);
var
  I, J: Integer;
begin
  Caption := 'Calculating';
  J := 0;
  try
    // long (and wrong) computation...
    for I := 1000 downto 0 do
      J := J + J div I;
    Show ('Total: ' + J.ToString);
  finally
    Caption := 'Finished';
  end;
end;
```

When the program executes this function, it always resets the cursor, whether an exception (of any sort) occurs or not. The drawback to this version of the function is that it doesn't handle the exception.

# Finally And Except

Curiously enough, in the Object Pascal language a try block can be followed by either an except or a finally statement but not both at the same time. Given you'd often want to have both blocks, the typical solution is to use nested try blocks, associating the inner one with a finally statement and the external one with an except statement or vice versa, as the situation requires. Here is the code of this third button of the ExceptFinally application project: