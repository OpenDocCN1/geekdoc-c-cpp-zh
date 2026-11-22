
You can assign the same method to different events in code, as shown above, but also at design time. When you select an event in the Object Inspector, you can press the arrow button on the right of the event name to see a drop-down list of "compatible" methods—a list of methods having the same method pointer type. This makes it easy to select the same method for the same event of different components. In some cases, you can also assign the same handler to different compatible events of the same component.

## Adding an Event to the TDate Class

As we've added some properties to the TDate class, we can now add an event. The event is going to be very simple. It will be called OnChange, and it can be used to warn the user of the component that the value of the date has changed. To define an event, we simply define a property corresponding to it, and we add some data to store the actual method pointer the event refers to. These are the new definitions added to the class in the dateEvent application project:

```
type
  TDate = class
  private
    FOnChange: TNotifyEvent;
    ...
  protected
    procedure DoChange; dynamic;
  public
    property OnChange: TNotifyEvent
      read FOnChange write FOnChange;
    ...
  end;
```

The property definition is actually very simple. A developer using this class can assign a new value to the property and, hence, to the FOnChange private field. The field is generally unassigned when the program starts: event handlers are for users of the component, not the component writer. A component writer needing some behavior will add it to the component methods.

In other words, the TDate class simply accepts an event handler and calls the method stored in the FOnChange field when the value of the date changes. Of course, the call takes place only if the event property has been assigned.

The DoChange method (declared as a dynamic method as is traditional with event firing methods) makes the test and the method call:

```
procedure TDate.DoChange;
begin
  if Assigned(FOnChange) then
    FOnChange(Self);
end;
```

> **note** As you might remember from Chapter 8, a dynamic method is similar to a virtual method, but uses a different implementation that reduced the memory footprint to the expense of a slightly slower call.

The DoChange method in turn is called every time one of the values changes, as in the following code:

```
procedure TDate.SetValue(y, m, d: Integer);
begin
  fDate := EncodeDate(y, m, d);
  // fire the event
  DoChange;
end;
```

Now if we look at the program that uses this class, we can simplify its code considerably. First, we add a new custom method to the form class:

```
type
  TDateForm = class(TForm)
  ...
  procedure DateChange(Sender: TObject);
  ...
```

The code of this method simply updates the label with the current value of the Text property of the TDate object:

```
procedure TDateForm.DateChange;
begin
  LabelDate.Text := TheDay.Text;
end;
```

This event handler is then installed in the FormCreate method:

```
procedure TDateForm.FormCreate(Sender: TObject);
begin
  TheDay := TDate.Init(7, 4, 1995);
  LabelDate.Text := TheDay.Text;
  // assign the event handler for future changes
  TheDay.OnChange := DateChange;
end;
```

Well, this seems like a lot of work. Was I lying when I told you that the event handler would save us some coding? No. Now, after we've added some code, we can completely forget about updating the label when we change some of the data of the object. Here, as an example, is the handler of the OnClick event of one of the buttons:

```
procedure TDateForm.BtnIncreaseClick(Sender: TObject);
begin
  TheDay.Increase;
end;
```

The same simplified code is present in many other event handlers. Once we have installed the event handler, we don't have to remember to update the label continually. That eliminates a significant potential source of errors in the program. Also note that we had to write some code at the beginning because this is not a component installed in the development environment but simply a class. With a component, you simply select the event handler in the Object Inspector and write a single line of code to update the label. That's all.

This brings us to the question, how difficult is it to write a new component in Object Pascal? It's actually so simple that I'm going to show you how to do it in the next section.

This is meant to be just a short introduction to the role of properties and events and to writing components. A basic understanding of these features is important for every Object Pascal programmer. This book doesn't delve into the detail of writing custom components.

## Creating a TDate Component

Now that we understand properties and events, the next step is to see what is a component. We'll briefly explore this topic by turning our TDate class into a component. First, we have to inherit our class from the TComponent class, instead of the default TObject class. Here is the code:

```
type
  TDate = class (TComponent)
  public
    constructor Create(AOwner: TComponent); overload; override;
    constructor Create(y, m, d: Integer); reintroduce; overload;
```

As you can see, the second step was to add a new constructor to the class, overriding the default constructor for components to provide a suitable initial value. Because there is an overloaded version, we also need to use the reintroduce directive for it, to avoid a warning message from the compiler. The code of the new constructor simply sets the date to today's date, after calling the base class constructor:

```
constructor TDate.Create(AOwner: TComponent);
var
  Y, D, M: Word;
begin
  inherited Create(AOwner);
  // today...
  fDate := Date;
```

Having done this, we need to add to the unit that defines our class (the Dates unit of the DateComp application project) a Register procedure. (Make sure this identifier start with an uppercase R, otherwise it won't be recognized.) This is required in order to add the component to the IDE. Simply declare the procedure, which requires no parameters, in the interface portion of the unit, and then write this code in the implementation section:

```
procedure Register;
begin
  RegisterComponents('sample', [TDate]);
end;
```

This code adds the new component to the Sample page of the Tools Palette, creating the page if necessary.

The last step is to install the component. For this we need to create a package, which is a special type of application project hosting components. All you have to do is:

- Select the File | New | Other menu of the IDE, opening the New Items dialog box
- Select "Package"
- Save the package with a name (possibly in the same folder with the unit with the actual package code)
- In the newly created package project, in the Project Manager pane, right click on the Contains node to add a new unit to the project and select the unit with the TDate component class.
- Now in the Project Manager you can right click on the package node and not only issue a Build command but also select the Install menu item, to install the component in the development environment
- If you start with the code above that comes with the book, all you have to do is the last step of the sequence above: Open the datePackage project from the DateComp folder and compile and install it.

If you now create a new project and move to the Tools Palette, you should see the new component under Sample. Simply start typing its name to search for it. This will be shown using the default icon for components. At this point you can place the component on a form and start manipulating its properties in the Object Inspector, as you can see in Figure 10.2. You can also handle the OnChange event in a much easier way than in the last example.

**Figure 10.2:**
The properties of our new TDate component in the Object Inspector

![](img/47bdac4d840fa912ac17517f9e6c54fe_299_0.png)

Besides trying to build your own sample application using this component (something I really suggest you do), you can now open the DateComponent application project, which is an updated version of the component we've built step-by-step over the last few sections of this chapter. This is basically a simplified version of the DateEvent application project, because now the event handler is directly available in the Object Inspector.

**note** If you open the DateCompTest application project before compiling and installing the specific component package (DatePackage application project), the IDE won't recognize the component as it opens the form and will give you an error message. You won't be able to compile the program or make it work properly until you install the new component.

## Implementing Enumeration Support in a Class

In Chapter 3 we have seen how you can use a for-in loop as an alternative to a classic for loop. In that section I described how you can use for-in loops for arrays, strings, sets and some other system data types. It is possible to apply such a loop to any class, as long as it defines enumeration support. While the most obvious example will be classes that contain lists of elements, from a technical point of view this feature is quite open ended.

There are two rules you have to follow to support enumerating the elements of a class in Object Pascal: add a method call GetEnumerator that returns a class (the actual enumerating class); define this enumerating class with a next method and a Current property, the first for navigating among elements and the second for
