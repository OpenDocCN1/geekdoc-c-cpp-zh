This is done using the RTTI generated for published fields (which was originally the only kind of RTTI available in Object Pascal until extended RTTI, covered in Chapter 16, was introduced).

**note** Technically it is not really compulsory to use published fields for components. You can make your code more OOP savvy by making them private. However, this does require extra runtime code. I'll explain this a little more in the last section of this chapter, "RAD and OOP".

# # Automatic RTTI

Another special behavior of the Object Pascal compiler, is that if you add the published keyword to a class, which doesn't inherit from TPersistent, the compiler will automatically enable RTTI generation automatically adding the {$M+} behavior.

Suppose you have this class:

```
type
  TMYTestClass = class
  private
    FValue: Integer;
    procedure SetValue(const Value: Integer);
  published
    property Value: Integer read FValue write SetValue;
  end;
```

The compiler shows a warning like:

```
[dcc32 Warning] AutorTTIForm.pas(27): W1055 PUBLISHED caused RTTI ($M+)
to be added to type 'TMYTestClass'
```

What happens is that the compiler automatically injects the {$M+} directive in the code, as you can see in the AutorTTI application project, which include the code above.

In this program, you can write the following code, that uses a dynamic access to a property (using the old-fashioned System.TypInfo unit):

```
uses
  TypInfo;

procedure TFormAutoRtti.btnTetClick(Sender: TObject);
var
  test1: TMyTestClass;
begin
  test1 := TMyTestClass.Create;
  try
    test1.Value := 22;
    Memo1.Lines.Add (GetPropValue (test1, 'Value'));
  finally
    test1.Free;
  end;
```