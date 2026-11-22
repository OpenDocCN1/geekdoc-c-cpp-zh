
A related feature, passing properties by reference, is described later in this chapter. However it is a little used feature that requires a specific compiler setting to be enabled, and is certainly not a mainstream capability.

## Code Completion for Properties

If adding properties to a class might seem tedious work, the editor of the IDE lets you easily auto-complete properties when you write the initial part of a property declaration (within a class), like the following:

```
type
  TMyClass = class
  public
    property Month: Integer;
  end;
```

Press the Ctrl+Shift+C key combination while the cursor is on the property declaration and you'll get a new field added to the class along with a new setter method, with the proper mapping in the property definition and the complete implementation of the setter method, which adds up changing the property value as expected.

In other words, the code above with a single key stroke (or using the equivalent item in the local menu of the editor) becomes:

```
type
  TMyClass = class
  private
    FMonth: Integer;
    procedure SetMonth(const Value: Integer);
  public
    property Month: Integer read FMonth write SetMonth;
  end;
```

```
{ TMyClass }
procedure TMyClass.SetMonth(const Value: Integer);
begin
  FMonth := Value;
end;
```

Would you want also a getter method, replace the read portion of the definition with GetMonth, like in:

```
property Month: Integer read GetMonth write SetMonth;
```

Then press Ctrl+Shift+C again and the function will also be added, but this time with no predefined code for accessing the value:

```
function TMyClass.GetMonth: Integer;
begin
end;
```

## Adding Properties to Forms

Let's look at a specific example of encapsulation using properties. Rather than building a custom class, this time I'm going to modify the form class that the IDE generates for each visual form you create... and I'm also going to take advantage of Class Completion.

When an application has multiple forms, it is often handy to be able to access information of one form from another. You might be tempted to add a public field, but that's invariably a bad idea. Every time you want to make some information of a form available to other forms, you should rather use a property.

Simply write in the form class declaration the property name and type:

```
property Clicks: Integer;
```

Then press Ctrl+Shift+C to activate Code Completion. You'll see the following effect:

```
type
  TFormProp = class(TForm)
  private
    FClicks: Integer;
    procedure SetClicks(const value: Integer);
  public
    property Clicks: Integer
    read FClicks write SetClicks;
  end;
```

```
implementation
procedure TFormProp.SetClicks(const Value: Integer);
begin
  FClicks := Value;
end;
```

Needless to say this saves you a lot of typing. Now when a user clicks on a form you can increase the click count by writing the following line, as I've done in the OnMouseDown event of the form of the FormProperties application project:

```
Clicks := Clicks + 1;
```

You might wonder, what about increasing FClicks directly? Well, in this specific scenario that might work, but you might as well use the SetClicks method to update the user interface and actually display the current value. If you bypass the property and access the field directly, the side effects of the setter won't be executed and the display might get out of sync.

The other advantage of this encapsulation is that from another form you would be able to refer to the number of clicks, in a properly abstracted way. In fact, properties in form classes can be used to access custom values but also to encapsulate the access to the components of the form. For example, if you have a form with a label used to display some information, and you want to modify the text from a secondary form, you might be tempted to write:

```
Form1.StatusLabel.Text := 'new text';
```

This is a common practice, but it's not a good one because it doesn't provide any encapsulation of the form structure or components. If you have similar code in many places throughout an application, and you later decide to modify the user interface of the form (replacing the `StatusLabel` object with another control), you'll have to fix the code in many places.

The alternative is to use a method or, even better, a property, to hide the specific control. You can follow the steps above to add a property with both reading and writing methods, or type them in full like in:

```
property StatusText: string read GetStatusText write SetStatusText;
```

and press the Ctrl+Shift+C combination again, to let the editor add the definition of both methods for reading and writing the property:

```
function TFormProp.GetStatusText: string;
begin
  Result := LabelStatus.Text;
end;

procedure TFormProp.SetStatusText(const Value: string);
begin
  LabelStatus.Text := Value;
end;
```

Notice that in this case the property is not mapped to a local field of a class, but to the field of a sub-object, the label (in case you used automatic code generation, remember to actually delete the `FStatusText` property the editor might have added on your behalf).

In the other forms of the program, you can simply refer to the `StatusText` property of the form, and if the user interface changes, only the `Set` and `get` methods of the property are affected. Also you can even do the same inside the original form, making the code of the two properties more independent:

```
procedure TFormProp.SetClicks(const Value: Integer);
begin
  FClicks := Value;
  StatusText := FClicks.ToString + ' clicks';
end;
```

## Adding Properties to the TDate Class

In Chapter 7 I built a TDate class. Now we can extend it by using properties. This new application project, DateProperties, is basically an extension of the ViewDate application project of Chapter 7. Here is the new declaration of the class. It has some new methods (used to set and get the values of the properties) and four properties:

```
type
  TDate = class
  private
    fDate: TDateTime;
    function GetYear: Integer;
    function GetDay: Integer;
    function GetMonth: Integer;
    procedure SetDay(const Value: Integer);
    procedure SetMonth(const Value: Integer);
    procedure SetYear(const Value: Integer);
  public
    constructor Create; overload;
    constructor Create(y, m, d: Integer); overload;
    procedure SetValue(y, m, d: Integer); overload;
    procedure SetValue(NewDate: TDateTime); overload;
    function LeapYear: Boolean;
    procedure Increase(NumberOfDays: Integer = 1);
    procedure Decrease(NumberOfDays: Integer = 1);
    function GetText: string; virtual;
    property Day: Integer read GetDay write SetDay;
    property Month: Integer read GetMonth write SetMonth;
    property Year: Integer read GetYear write SetYear;
    property Text: string read GetText;
  end;
```

The Year, Day, and Month properties read and write their values using corresponding methods. Here are the two related to the Month property:

```
function TDate.GetMonth: Integer;
var
  y, m, d: word;
begin
  DecodeDate(fDate, y, m, d);
  Result := m;
end;
procedure TDate.SetMonth(const Value: Integer);
begin
  if (Value < 1) or (Value > 12) then
    raise EDateOutOfRange.Create('Invalid month');
  SetValue(Year, Value, Day);
end;
```

The call to SetValue performs the actual encoding of the date, raising an exception in the case of an error. I've defined a custom exception class, which is raised every time a value is out of range:

```
type
  EDateOutOfRange = class(Exception);
```

The fourth property, Text, maps only to a read method. This function is declared as virtual, because it is replaced by the TNewDate subclass. There is no reason the Get or Set method of a property should not use late binding (a feature explained at length in Chapter 8).

What is important to acknowledge in this example is that the properties do not map directly to data. They are simply computed from information stored in a different type and with a different structure than the properties seem to imply.

Having updated the class with the new properties, we can now update the example to use properties when appropriate. For example, we can use the Text property directly, and we can use some edit boxes to let the user read or write the values of the three main properties. This happens when the btnRead button is pressed:

```
procedure TDateForm.BtnReadClick(Sender: TObject);
begin
  EditYear.Text := IntToStr(TheDay.Year);
  EditMonth.Text := IntToStr(TheDay.Month);
  EditDay.Text := IntToStr(TheDay.Day);
end;
```

The btnWrite button does the reverse operation. You can write the code in either of the two following ways:

```
// direct use of properties
TheDay.Year := StrToInt(EditYear.Text);
TheDay.Month := StrToInt(EditMonth.Text);
TheDay.Day := StrToInt(EditDay.Text);

// update all values at once
TheDay.SetValue(StrToInt(EditMonth.Text),
  StrToInt(EditDay.Text),
  StrToInt(EditYear.Text));
```

The difference between the two approaches relates to what happens when the input doesn't correspond to a valid date. When we set each value separately, the program might change the year and then raise an exception and skip executing the rest of the code, so that the date is only partially modified. When we set all the values at once, either they are correct and are all set, or one is invalid and the date object retains the original value.
