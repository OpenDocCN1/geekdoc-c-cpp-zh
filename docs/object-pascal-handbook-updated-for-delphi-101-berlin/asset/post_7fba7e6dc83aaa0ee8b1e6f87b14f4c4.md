
```
base := TBase.Create;
base.One;
base.Two;
```

There are two interesting features that make class static methods useful in Object Pascal. The first is that they can be used to define class properties, as described in a coming section. The second is that class static methods are fully C-language compatible, as explained below.

## Static Class Methods and Windows API Callbacks

The fact they have no hidden self parameter implies static class methods can be passed to the operating system (for example, on Windows) as callback functions. In practice, you can declare a static class method with the stdcall calling convention and use it as a direct Windows API callback, as I've done for the TimerCallback method of the staticCallback application project:

```
type
  TFormCallback = class(TForm)
    TListBox: TListBox;
    procedure FormCreate(Sender: TObject);
    private
      class var
        nTimerCount: Integer;
    public
      procedure TimerCallback (hWnd: THandle;
        uMsg, idEvent, dwTime: cardinal); static; stdcall;
  end;
```

The class data is used by the callback as a counter. The onCreate handler calls the SetTimer API passing the address of the class static procedure:

```
procedure TFormCallback.FormCreate(Sender: TObject);
var
  callback: TFNTimerProc;
begin
  nTimerCount := 0;
  callback := TFNTimerProc(@TFormCallback.TimerCallback);
  SetTimer(handle, TIMERID, 1000, callback);
end;
```

> The parameter to TFNTimerProc is a method pointer which is why the name of the class static method is proceeded by an @. We need to get the method address, not execute it.

Now the actual callback function increases the timer and updates the form, referring to it using the corresponding global variable, as a class method cannot refer to the form as self:

```
class procedure TFormCallback.TimerCallback(
  hWnd: THandle; uMsg, idEvent, dwTime: Cardinal);
begin
  try
    Inc(nTimerCount);
    FormCallback.ListBox1.Items.Add(
      IntToStr(nTimerCount) + ' at ' + TimeToStr(Now));
  except on E: Exception do
    Application.HandleException(nil);
  end;
end;
```

The try-except block is there to avoid any exception being sent back to Windows... a rule you have to follow consistently for callback or DLL functions.

## Class Data

Class data is data shared among all objects of the class, offering global storage but class specific access (including access limitations). How do you declare class data? Simply by defining a new section of the class marked with the class var keyword combination:

```
type
  TMYData = class
    private
    class var
      ClassCount: Integer;
    public
    class function GetCommon: Integer;
```

The class var section introduces a block of one or more declarations. You can use a var section (which is a new way to use this keyword) to declare other instance fields in the same section (private below):

```
type
  TMYData = class
    private
    class var
      CommonCount: Integer;
    var
      MoreObjectData: string;
    public
    class function GetCommon: Integer;
```

In addition to declaring class data, you can also define class properties, as we'll see in the next section.

### Class Properties

As I mentioned, one of the reasons for using class static methods is to implement class properties. What is a class property? Like a standard property it is a symbol attached to read and write mechanisms. Unlike a standard property it relates to the class and must be implemented using either class data or class static methods. The TBase class (again, from the ClassStatic application project) has two class properties defined in the two different ways:

```
type
  TBase = class
  private
    class var
      fMyName: string;
  public
    class function GetMyName: string; static;
    class procedure SetMyName (Value: string); static;
  class property MyName: string
    read GetMyName write SetMyName;
  class property DirectName: string
    read fMyName write fMyName;
  end;
```

### A Class with an Instance Counter

As I mentioned, class data and class methods can be used to hold information regarding a class as a whole. An example of this type of information could be the number of instances of the class that have been created so far... minus those that have already been destroyed.

The countobj application project shows this scenario. The program is not terribly useful, given I preferred to focus only on the specific problem and its solution. In other words, the target object has a very simple class, just storing a numeric value:

```
type
  TCountedObj = class (TObject)
  private
    FValue: Integer;
  class var
    FTotal: Integer;
    FCurrent: Integer;
  public
    constructor Create;
    destructor Destroy; override;
    property Value: Integer read FValue write FValue;
  public
    class function GetTotal: Integer;
    class function GetCurrent: Integer;
  end;
```

Every time an object is created, the program increments both counters after calling the constructor of the base class (if any). Every time an object is destroyed, the counter current objects counter is decreased:

```
constructor TCountedObj.Create (AOwner: TComponent);
begin
  Inherited Create;
  Inc(FTotal);
  Inc(FCurrent);
end;
```

```
destructor TCountedObj.Destroy;
begin
  Dec(FCurrent);
  Inherited Destroy;
end;
```

The class information can be accessed without having to refer to a specific object. In fact, it might as well be that at a given time there are no objects in memory:

```
class function TCountedObj.GetTotal: Integer;
begin
  Result := FTotal;
end;
```

```
// display status
Label1.Text := TCountedObj.GetCurrent.ToString + '/' +
TCountedObj.GetTotal.ToString;
```

This code is executed in a timer, which updates a label, so it doesn't need to refer to any specific object instance nor it is triggered directly by any manual operation. The buttons in the application project, instead, just create and free some of the objects... or leave some around in memory (in fact the program has some potential memory leaks).

## Class Constructors (and Destructors)

Class constructors offer a way to initialize data that relates to a class, and they have the role of class initializers, as they really don't end up constructing anything. A class constructor has nothing to with a standard instance constructor: It is merely code used to initialize the class itself once, before the class is used. For example, a class constructor can set initial values for class data, load configuration or support files for the class, and so on.

In Object Pascal a class constructor is an alternative to the unit initialization code. In case both exist (in a unit), the class constructor will be executed first and then the unit initialization code. Oppositely, you can define a class destructor that will be executed after the finalization code.

A significant difference, however, is that while the unit initialization code is invariably executed if the unit is compiled in the program, the class constructor and destructor are linked only if the class is actually used. This means that the use of class constructor is much more linker friendly than the use of initialization code.

> **note** In other words, with class constructors and destructors, if the type is not linked the initialization code is not part of the program and not executed; in the traditional case the opposite is true, the initialization code might even cause the linker to bring in some of the class code, even if it is never actually used anywhere else. In practical terms, this was introduced along with the gesturing framework, a rather large amount of code that is not compiled into the executable if it is not used.

In terms of code, you can write the following (taken from the ClassCtor application project):

```
type
  TTestClass = class
  public
    class var
      StartTime: TDateTime;
      EndTime: TDateTime;
    class constructor Create;
    class destructor Destroy;
  end;
```

The class has two data fields, initialized by the class constructor, and modified by a class destructor, while the initialization and finalization sections of the unit uses these data fields:

```
class constructor TTestClass.Create;
begin
  StartTime := Now;
end;

class destructor TTestClass.Destroy;
begin
  EndTime := Now;
end;

initialization
  ShowMessage(TimeToStr(TTestClass.StartTime));

finalization
  ShowMessage(TimeToStr(TTestClass.EndTime));
