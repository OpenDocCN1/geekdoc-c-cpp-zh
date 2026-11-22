As a (rather simple) example I've written the BinaryFiles application project. In its first part this program writes a couple of binary elements to a file (the value of a property and the current time) and reads them back, re-assigning the property value:

```
```pascal
procedure TFormBinary.btnWriteClick(Sender: TObject);
var
  bw: TBinaryWriter;
begin
  bw := TBinaryWriter.Create('test.data', False);
  try
    bw.Write(Left);
    bw.Write(Now);
    Log ('File size: ' + IntToStr (bw.BaseStream.Size));
  finally
    bw.Free;
  end;
end;
```
```

```
```pascal
procedure TFormBinary.btnReadClick(Sender: TObject);
var
  br: TBinaryReader;
  time: TDateTime;
begin
  br := TBinaryReader.Create('test.data');
  try
    Left := br.ReadInt32;
    Log ('Left read: ' + IntToStr (Left));
    time := br.ReadDouble;
    Log ('Time read: ' + TimeToStr (time));
  finally
    br.Free;
  end;
end;
```
```

The key rule in using these reader and writer classes is that you have to read the data in the same order you wrote it, or else you'll totally mess up the data. In fact, only the binary data of individual fields is saved, with no information about the field itself. Nothing prevents you from interposing data and metadata in the file, like saving the size of the next data structure before the actual value or a token referring the field.

# # Building Strings and String Lists

After having a look at files and streams, I want to spend a little time focusing on ways of manipulating string and lists of strings. These are very common operations