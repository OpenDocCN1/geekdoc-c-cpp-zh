interface that lets a user select any two the items and compare the selected objects, both using Equals and doing a direct reference comparison.

Here are some of the results:

```
Comparing a01 and a04
Equals: False
Reference = False

Comparing a02 and a03
Equals: True
Reference = True

Comparing a03 and a04
Equals: True
Reference = False
```

The program has another button used to test some of these methods for the button itself:

```
var
  btn2: TButton;
begin
  btn2 := btnTest;
  Log ('Equals: ' +
    BoolToStr (btnTest.Equals (btn2), True));
  Log ('Reference = ' +
    BoolToStr (btnTest = btn2, True));
  Log ('GetHashCode: ' +
    IntToStr (btnTest.getHashCode));
  Log ('ToString: ' + btnTest.ToString);
end;
```

The output is the following (with a hash value that changes upon execution):

```
Equals = True
Reference = True
GetHashCode: 28253904
ToString: TButton
```

# TObject Class Summary

As a summary, this is the complete interface of the TObject class in the latest version of the compiler (with most of the IFDEF and low-level overloads omitted, along with private and protected sections):

```
type
  TObject = class
  public
    constructor Create;
    procedure Free;
    procedure DisposeOf;
```