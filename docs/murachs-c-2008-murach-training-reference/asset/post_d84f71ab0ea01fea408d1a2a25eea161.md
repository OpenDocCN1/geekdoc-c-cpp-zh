
## How inheritance works

![](img/d01353d46586237b3644ce924377c2d1_414_0.png)

## Description

- Inheritance lets you create a new class based on an existing class. Then, the new class inherits the properties, methods, and other members of the existing class.
- A class that inherits from an existing class is called a derived class, child class, or sub-class. A class that another class inherits is called a base class, parent class, or superclass.
- A derived class can extend the base class by adding new properties, methods, or other members to the base class. It can also replace a member from the base class with its own version of the member. Depending on how that’s done, this is called hiding or overriding.
- When you create a new form in C++, the form inherits the .NET Framework class named System::Windows::Forms::Form. As a result, all C++ forms inherit the members defined by this base class. Then, as you add controls and code to the form, you extend the base class by creating new properties and methods.

## How the .NET Framework uses inheritance

Figure 14-2 shows that inheritance is used extensively throughout the .NET Framework. This figure shows a portion of the inheritance hierarchy that's used by several of the Windows form control classes in the System::Windows::Forms namespace.

The Control class provides features that are common to all Windows form controls. For example, the Control class provides properties such as Visible and Enabled to indicate whether a control is visible and enabled, a Text property that specifies the text associated with a control, as well as properties that specify a control's display location. The Control class also provides the Focus method, which lets you move the focus to a control. Because these features are provided by the Control class, they are available to all Windows form controls.

The shaded classes in this figure are nine of the form control classes you've learned about so far in this book. Note that all of these classes are derived directly or indirectly from the Control class. For example, the GroupBox and Label controls inherit the Control class directly. However, the other controls inherit classes that are derived from the Control class.

The Button, CheckBox, and RadioButton classes, for example, all inherit the ButtonBase class. This class provides features that are common to all types of button controls. For example, the Image property of this class lets you display an image on a button control.

Similarly, combo boxes and list boxes have common features that are provided by the ListControl class. The most important of these are the Items property, which provides access to the list that's displayed by the control, and the SelectedIndex, SelectedValue, and SelectedItem properties, which let you access the item that's selected in the list.

Likewise, the TextBoxBase class provides some features that are common to text box controls. That includes the MultiLine property that lets you display multiple lines and the ReadOnly property that lets you create read-only text boxes. By the way, if you're wondering why an intermediate TextBoxBase class is used in the TextBox hierarchy, it's because the .NET Framework provides a second type of text box, called a RichTextBox, that also inherits TextBoxBase. Because the RichTextBox control isn't covered in this book, however, I didn't include it in this figure.

You may be surprised to learn that the Form class itself is also derived from the Control class by way of two other classes: ContainerControl and ScrollableControl. A form's ability to contain other controls is provided by the ContainerControl class. And a form's ability to display scroll bars if its controls can't all be displayed at once is provided by the ScrollableControl class.

Don't be dismayed by the amount of detail presented in this figure. In fact, the actual inheritance hierarchy for the classes in the System::Windows::Forms namespace is far more complicated than indicated here. The intent of this figure is simply to illustrate that inheritance is a feature that's used extensively within the .NET Framework.

## The inheritance hierarchy for form control classes

![](img/d01353d46586237b3644ce924377c2d1_416_0.png)

## Description

- The .NET Framework uses inheritance extensively in its own classes. For example, inheritance is used throughout the System::Windows::Forms namespace.
- All of the control classes are derived from a base Control class. This class provides properties and methods that all controls have in common, such as Tag and Text. Like all classes, the Control class is ultimately derived from System::Object.
- Some controls have an additional layer of inheritance. For example, the ListControl class provides features common to ListBox and ComboBox controls, such as the SelectedValue property.
- The fully qualified name of a class includes the name of the namespace that the class belongs to. For example, the fully qualified name for the ComboBox control is System::Windows::Forms::ComboBox.

## Methods inherited from the System::Object class

Every class implicitly inherits the System::Object class. In other words, the System::Object class is the base class for every class, including user-defined classes. This means that all classes inherit the methods that are defined for the System::Object class. These methods are summarized in figure 14-3. I’ll describe the GetType method later in this chapter, and I’ll describe each of the other methods now.

Although the methods of the System::Object class are available to every class, a derived class can provide its own implementation of one or more of these methods. As a result, these methods may work differently from class to class.

For example, the default implementation of the ToString method returns the fully qualified name of the object’s type. Because that’s not very useful, it’s common to override the ToString method to provide a more useful string representation. For example, a Customer class might override the ToString method so it returns the customer’s name.

The Equals and GetHashCode methods are often used to provide a way to compare objects using values rather than instance references. Notice also that the Object class has a static ReferenceEquals method that provides the same function as the static Equals method. The ReferenceEquals method lets you test two objects for reference equality even if the class overrides the Equals method.

C++ uses a mechanism known as garbage collection to automatically manage memory. When the garbage collector determines that the system is running low on memory and that the system is idle, it frees the memory for any objects that don’t have any more references to them. Before it does that, though, it calls the Finalize method for each of those objects, even though the default implementation of this method doesn’t do anything. Although you can override the Finalize method to provide specific finalization code for an object, you rarely need to do that.

The last method shown in this figure is MemberwiseClone. You can use this method to create a simple copy of an object that doesn’t expose other objects as properties or fields. You’ll learn more about cloning objects in the next chapter.

## Methods of the System::Object class

| Method | Description |
| :--- | :--- |
| `ToString()` | Returns a string that contains the fully qualified name of the object's type. |
| `Equals(object)` | Returns true if this object refers to the same instance as the specified object. Otherwise, it returns false, even if both objects contain the same data. |
| `Equals(object1, object2)` | A static version of the Equals method that compares two objects to determine if they refer to the same instance. |
| `ReferenceEquals(object1, object2)` | A static method that determines whether two object references refer to the same instance. This method is typically not overridden, so it can be used to test for instance equality in classes that override the Equals method. |
| `GetType()` | Returns a Type object that represents the type of an object. |
| `GetHashCode()` | Returns the integer hash code for an object. |
| `Finalize()` | Frees resources used by an object. This method is called by the garbage collector when it determines that there are no more references to the object. |
| `MemberwiseClone()` | Creates a shallow copy of an object. For more information, refer to chapter 15. |

## Description

- System::Object is the root base class for all classes. In other words, every class inherits either System::Object or some other class that ultimately inherits System::Object. As a result, the methods defined by System::Object are available to all classes.
- When creating classes, it's a common practice to override the ToString and Equals methods so they work appropriately for each class. For example, the ToString method might return a value that uniquely identifies an object. And the Equals method might compare two objects to see if their values are equal.
- The hash code for an object is an integer that uniquely identifies the object. Given the same data, each instance of an object should return the same hash code. A common way to implement the GetHashCode method is to return String()->GetHashCode(). This returns the hash code of the object's ToString() result.
- In general, you don't need to override the Finalize method for an object, even though its default implementation doesn't do anything. That's because the .NET garbage collector automatically reclaims the memory of an object whenever it needs to. Before it does that, though, it calls the Finalize method of the object.
