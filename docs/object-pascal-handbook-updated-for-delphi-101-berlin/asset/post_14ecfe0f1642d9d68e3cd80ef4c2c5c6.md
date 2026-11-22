
You might use unit variables (declared in the implementation portion of the unit) for data shared among multiple instances of the form class, but it is much better to use class data (explained in Chapter 12).

## Tip 7: Never Use Form1 In TForm1 Methods

You should never refer to a specific object in a method of the class of that object. In other words, never refer to Form1 in a method of the TForm1 class. If you need to refer to the current object, use the Self keyword. Keep in mind that most of the time this is not needed, as you can refer directly to methods and data of the current object. If you don't follow this rule, you'll get into real trouble when you create multiple instances of the form.

## Tip 8: Seldom Use Form1 In Other Forms

Even in the code of other forms, try to avoid direct references to global objects, such as Form1. It is much better to declare local variables or private fields to refer to other forms. For example, the main form of a program can have a private field referring to a dialog box. Obviously this rule becomes essential if you plan creating multiple instances of the secondary form. You can keep a list in a dynamic array of the main form, or simply use the Forms array of the global Screen object to refer to any form currently existing in the application.

## Tip 9: Remove the Global Form1 Variable

Actually, my suggestion is to remove the global form object which is automatically added by the IDE to the project as you add a new form to it, like Form1. This is possible only if you disable the automatic creation of that form, something which I suggest you should get rid of anyway. Alternatively, you can delete the corresponding line used to create the form from the project source code.

I think that removing the global form object is very useful for Object Pascal newcomers, who then won't get confused between the class and the global object anymore. In fact, after the global object has been removed, any reference to it will result in an error.

## Tip 10: Add Form Properties

As I’ve already discussed in the section “Adding Properties to Forms” in this chapter, when you need data for a form, add a private field. If you need to access this data from other classes, then add properties to the form. With this approach you will be able to change the code of the form and its data (including its user interface) without having to change the code of other forms or classes. You should also use properties or methods to initialize a secondary form or dialog box, and to read its final state. The initialization can also be performed using a constructor, as I have already described.

## Tip 11: Expose Components Properties

When you need to access the status of another form, you should not refer directly to its components. This would bind the code of other forms or classes to the user interface, which is one of the portions of an application subject to most changes. Rather, declare a form property mapped to the component property: this is accomplished with a get method that reads the component status and a set method that writes it. Suppose you now change the user interface, replacing the component with another one. All you have to do is fix the get and set methods related with the property, you won’t have to check and modify the source code of all the forms and classes which might refer to that component.

## Tip 12: Use Array Properties When Needed

If you need to handle a series of values in a form, you can declare an array property. In case this is an important information for the form you can make it also the default array property of the form, so that you can directly access its value by writing SpecialForm[3]. This was already covered for a more generic case than forms in the section “Using Indexed Properties”.

## Tip 13: Use Side-Effects In Properties

Remember that one of the advantages of using properties instead of accessing global data is that you can cause side-effects when writing (or reading) the value of a property. For example, you can draw directly on the form surface, set the values of multiple properties, call special methods, change the status of multiple components at once, or fire an event, if available.

Another related example is to use property getters to implement delayed creation. Rather than creating a sub-object in the class constructor, you can create it the first time it is needed, writing code like:

```
private
  FBitmap: TBitmap;
public
  property Bitmap: TBitmap read GetBitmap;

function TBitmap.GetBitmap: TBitmap;
begin
  if not Assigned (FBitmap) then
    FBitmap := ... // create it and initialize it
  Result := FBitmap;
end;
```

## Tip 14: Hide Components

Too often I hear OOP purists complaining because forms include the list of the components in the published section, an approach that doesn't conform to the principle of encapsulation. They are actually pointing out an important issue, but most of them seem to be unaware that the solution is at hand without rewriting the libraries or changing the language. The component references which are added to a form can be moved to the private portion, so that they won't be accessible by other forms. This way you can make compulsory the use of properties mapped to the components (see the section above) to access their status.

If the IDE places all the components in the published section, this is because of the way these fields are bound to the components created from the streaming file (DFM or FMX). When you set a component's name the VCL automatically attaches the component object to its reference in the form. This is possible only if the reference is published, because the streaming system uses the traditional RTTI and some TObject methods to perform the operation.

So what happens is that by moving the component references from the published to the private section you lose this automatic behavior. To fix the problem, simply make it manual, by adding the following code for each component in the OnCreate event handler of the form:

```
Edit1 := FindComponent('Edit1') as TEdit;
```

The second operation you have to do is register the component classes in the system, so that their RTTI information is included in the compiled program and made available to the system. This is needed only once for every component class, and only if you move all the component references of this type to the private section. You can add this call even if it is not required, as an extra call to the RegisterClasses method is harmless. The RegisterClasses call is usually added to the initialization section of the unit hosting the form:

```
RegisterClasses([TEdit]);
```

## Tip 15: Use an OOP Form Wizard

Repeating the two operations above for every component of every form is certainly boring and time consuming. To avoid this excessive burden, I've written a simple wizard which generates the lines of code to add to the program in a small window. You'll need to do a simple copy and paste operations for each form, as the wizard doesn't automatically place the source code in the initialization section of the unit.

How to get the wizard? You can find it as part of the “Cantools Wizards” at:

http://www.marcocantu.com/cantools

## Tips Conclusion (and Further Readings)

This is only a small collection of tips and suggestions for a more balanced RAD and OOP development model. Of course there is much more to this topic, which goes well beyond the focus of this book, which is primarily on the language itself, not the best practices for application architectures.

For more information you can check my blog and several other Delphi sources, but a particular mention goes to the recent books by Nick Hodges, including “Coding in Delphi” that you can find at:

http://www.codingindelphi.com/

## 11: interfaces

Contrary to what happens in C++ and a few other languages, the Object Pascal inheritance model doesn't support multiple inheritance. This means that each class can have only a single base class. The usefulness of multiple inheritance is a topic of heated debate. The absence of this construct in Object Pascal can be considered both a disadvantage (because you lose some of the power of C++) and an advantage (because you get a simpler language and fewer problems).

Note: Most of today's object-oriented programming languages do not support multiple inheritance, but use interfaces, including Java and C#. Multiple inheritance support remains mostly confined to the C++ language. Some dynamic object-oriented languages support mixins, a different, somewhat simpler, way to achieve something similar to multiple inheritance.

Interfaces provide the flexibility and power of declaring support for multiple interfaces implemented as a class, while avoiding the problems of inheriting multiple implementations. Rather than get bogged down in this debate, I'll simply assume that it is useful to treat a single object from multiple “perspectives”, to consider it as an object of different base classes. But before I build an example following this principle, we have to introduce the role of interfaces in Object Pascal and figure out how they work.

From a more general point of view, interfaces support a slightly different object-oriented programming model than classes. Objects implementing interfaces are subject to polymorphism for each of the interfaces they support. Indeed, the inter-
