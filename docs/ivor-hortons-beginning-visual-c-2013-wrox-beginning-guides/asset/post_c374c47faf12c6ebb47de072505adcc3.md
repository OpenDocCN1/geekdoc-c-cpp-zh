
I'll explain the notation for specifying ref class variables types in the next section. The get() and set() methods here are the same as the defaults that are created by the compiler but they could be more complicated. You can omit the set() method definition and just define a get() method, in which case the property will be read-only.

The C++/CX syntax for defining a class can include the partial keyword. This is used to specify that a class definition is not complete and there is an additional part of the definition elsewhere. The MainPage class that you have seen in the MemoryTest example is not the whole story. The definition you saw earlier complements a partial definition of the same class. You can see the partial definition if you switch to Class View, extend MainPage and then Partial Definitions in the pane by clicking the arrows at the left, then double-click MainPage. The class definition looks like this:

```
partial ref class MainPage :
    public ::Windows::UI::Xaml::Controls::Page,
    public ::Windows::UI::Xaml::Markup::IComponentConnector
{
public:
    void InitializeComponent();
    virtual void Connect(int connectionId, ::Platform::Object^ target);

private:
    bool _contentLoaded;
};
```

The pane tab showing this code appears in a pane at the extreme right with the tab shaded mauve. The Mauve tab is a "preview" tab (hover the mouse over the tab to see the Preview tooltip). Once you start typing into the document, then the Mauve tab becomes blue and moves to the left. When you change the XAML, the class will be updated. The class here is defined using the partial keyword, and the previous definition that you saw is combined with this to form the complete MainPage class. UI elements that you create using XAML will have corresponding members defined in this class that reference WinRT component objects.

## Variables of Ref Class Types

A variable of a ref class type is called a handle because it stores a reference to an object, not the object itself. A handle is like a smart pointer in standard C++. When you assign the value of one ref class variable to another, the handle is copied, not the object. The only way you can get two identical ref class objects is to create them explicitly. You specify a ref class type for a variable using the class type name followed by ^, which is referred to as a hat symbol. Here's an example of defining a ref class variable:

```
SolidColorBrush^ redBrush =
    ref new SolidColorBrush(Windows::UI::Colors::Red);
```

This defines redBrush as a handle to a SolidColorBrush object, which is an object that defines a brush that fills an area with a particular color. This ref class definition is in the Windows::UI::Xaml::Media namespace. A WinRT object is created using ref new, and is destroyed automatically when no reference to it exists. If you create a ref class object in a function and the only reference is stored in a local variable, the object will be destroyed when the function returns.

The argument to the SolidColorBrush constructor is a constant member of the Colors class. This class defines a large number of members that represent standard colors.

You can use the auto keyword when creating ref class objects:

```
auto redBrush = ref new SolidColorBrush(Windows::UI::Colors::Red);
```

This does the same as the previous statement.

You could create an array that holds handles to ref class objects like this:

```
auto brushes = ref new Platform::Array<SolidColorBrush^>(10);
```

The brushes array stores 10 handles to SolidColorBrush objects. You specify the element type between the angle brackets following the Array class name. Here it is SolidColorBrush^ — a handle to a SolidColorBrush object.

You can create an array of handles with a set of initializers:

```
Platform::Array<SolidColorBrush^>^ colors =
    {redBrush, greenBrush, blueBrush, yellowBrush};
```

The colors array is a handle to an array that will contain four elements initialized with the SolidColorBrush^ handles that appear between the brackets. You can omit the = here.

## Accessing Members of a Ref Class Object

You use the -> operator with an object reference to access a member of the object. Here's an example:

```
auto brush = ref new Windows::UI::Xaml::Media::SolidColorBrush();
brush->Color = Windows::UI::Colors::White;
```

This creates the brush reference to a SolidColorBrush object and sets its Color property to Colors::White. The notation for calling a method for an object is exactly the same as referencing a property — you just use -> between the handle and the method name.

## Event Handlers

A method that handles events for a UI element is a regular C++ function with a particular signature that will depend on the element type. A typical event handler declaration in a class looks like this:

```
void Button_Tapped_1(Platform::Object^ sender,
    Windows::UI::Xaml::Input::TappedRoutedEventArgs^ e);
```

This declaration for a button event handler was created automatically. It executes when the button is tapped on a tablet or when it is clicked with the mouse. The first parameter is the handle to the UI object that originated the event. You need to cast to the appropriate type before you use it. The second argument provides additional information about the event. Event handlers for UI elements generally have two parameters with the first parameter of type Platform::Object^ referencing the object originating the event. The type of the second parameter varies because it is a reference to an object representing the event. Generally, event handlers have a void return type. The address of an event handler is recorded in a delegate, which is an object that has similarities to a function pointer in standard C++.

The delegate type for button tapped events is defined as:

```
public delegate void RoutedEventHandler(
    Platform::Object^ sender, Windows::UI::Xaml::RoutedEventArgs^ e);
```

Any method that has the signature of this delegate can be added to a delegate of this type. The TappedRoutedEventArgs class is derived from RoutedEventArgs, so the Button_Tapped_1() handler function is consistent with this. You won't need to worry about the intricacies of delegates and event handler functions in this chapter because handler functions for UI component events are defined and registered automatically. All you have to worry about is what the handler function is going to do when it is called.

## Casting Ref Class References

In the previous section you learned that you receive a reference to the object causing an event as type Object^ and you must cast this in order to call methods for the type of object it actually is. You can use static_cast with references to WinRT objects, but it is better to use safe_cast<T> where T is the destination type. safe_cast<T> will throw a WinRT compatible exception if the cast fails.

Here's an example:

```
void Button_Tapped_1(Object^ sender, TappedRoutedEventArgs^ e)
{
    Button^ button = safe_cast<Button^>(sender);
    button->Background = redBrush;
}
```

The Button class is in the Windows::UI::Xaml::Controls namespace. The first statement in the handler casts sender to type Button^. The next sets the value of the Background property to redBrush.

## THE EXTENSIBLE APPLICATION MARKUP LANGUAGE (XAML)

XAML is a language that is defined in the eXtensible Markup Language (XML). XML is a meta-language that is used for defining a wide range of application-specific languages. XAML looks a bit like HTML in that it consists of tags and attributes with embedded text, but don't be fooled — XAML is quite different. There are rigid rules for writing XAML correctly; there's none of the flexibility you have when writing HTML. You use XAML to define a set of elements in a hierarchy that specify the UI for a Windows Store app. The UI for an application consists of one or more pages, and each page is defined by a separate XAML file with the extension .xaml.

The XAML definition for a page includes the controls and their layout. It also associates C++ functions with events that originate from user interaction with the controls in the UI. The XAML definition of a UI component will have an associated C++ class that encapsulates the component and its characteristics. A UI page defined by a .xaml file will have an associated .h file that contains the definition of the class, and an associated .cpp file that contains the class implementation.
