
The completed method should look like this:

```
private void findNameClick(object sender, RoutedEventArgs e)
{
    string text = phoneNumber.Text;
    if (!String.IsNullOrEmpty(text))
    {
        PhoneNumber personsPhoneNumber = new PhoneNumber(text);
        Name personsName = this.phoneBook[personsPhoneNumber];
        name.Text = personsName.Text;
    }
}
```

- 3. On the Build menu, click Build Solution. Correct any errors that occur.

## Run the application

- 1. On the Debug menu, click Start Without Debugging.

- 2. Type your name and phone number in the text boxes, and then click Add.

  When you click the Add button, the Add method stores the information in the phone book and clears the text boxes so that they are ready to perform a search.

- 3. Repeat step 2 several times with some different names and phone numbers so that the phone book contains a selection of entries. Note that the application performs no checking of the names and telephone numbers that you enter, and you can input the same name and telephone number more than once. To avoid confusion, please make sure that you provide different names and telephone numbers.

- 4. Type a name that you used in step 2 into the Name text box, and then click Search by Name.

  The phone number you added for this contact in step 2 is retrieved from the phone book and is displayed in the Phone Number text box.

- 5. Type a phone number for a different contact in the Phone Number text box, and then click Search by Phone.

  The contact name is retrieved from the phone book and is displayed in the Name text box.

- 6. Type a name that you did not enter in the phone book into the Name text box, and then click Search by Name.

  This time the Phone Number text box is empty, indicating that the name could not be found in the phone book.

- 7. Close the form, and return to Visual Studio 2010.

In this chapter, you have seen how to use indexers to provide array-like access to data in a class. You have learned how to create indexers that can take an index and return the corresponding value by using logic defined by the get accessor, and you have seen how to use the set accessor with an index to populate a value in an indexer.

- If you want to continue to the next chapter, keep Visual Studio 2010 running, and turn to Chapter 17.
- If you want to exit Visual Studio 2010 now, on the File menu, click Exit. If you see a Save dialog box, click Yes and save the project.

## Chapter 16 Quick Reference

| To | Do this |
| --- | --- |
| Create an indexer for a class or structure | Declare the type of the indexer, followed by the keyword `this` and then the indexer arguments in square brackets. The body of the indexer can contain a `get` and/or `set` accessor. For example:
struct RawInt
{
    ...
    public bool this[int index]
    {
        get { ... }
        set { ... }
    }
    ...
} |
| Define an indexer in an interface | Define an indexer with the `get` and/or `set` keywords. For example:
interface IRawInt
{
    bool this[int index] { get; set; }
} |
| Implement an interface indexer in a class or structure | In the class or structure that implements the interface, define the indexer and implement the accessors. For example:
struct RawInt : IRawInt
{
    ...
    public bool this[int index]
    {
        get { ... }
        set { ... }
    }
    ...
} |
| Implement an indexer defined by an interface by using explicit interface implementation in a class or structure | In the class or structure that implements the interface, specify the interface, but do not specify the indexer accessibility. For example:
struct RawInt : IRawInt
{
    ...
    bool IRawInt.this[int index]
    {
        get { ... }
        set { ... }
    }
    ...
} |

## Interrupting Program Flow and Handling Events

After completing this chapter, you will be able to:

- Declare a delegate type to create an abstraction of a method signature.
- Create an instance of a delegate to refer to a specific method.
- Call a method through a delegate.
- Define a lambda expression to specify the code for a delegate.
- Declare an event field.
- Handle an event by using a delegate.
- Raise an event.

Much of the code you have written in the various exercises in this book has assumed that statements execute sequentially. Although this is a common scenario, you will find that it is sometimes necessary to interrupt the current flow of execution and perform another, more important, task. When the task has completed, the program can continue where it left off. The classic example of this style of program is the Microsoft Windows Presentation Foundation (WPF) form. A WPF form displays controls such as buttons and text boxes. When you click a button or type text in a text box, you expect the form to respond immediately. The application has to temporarily stop what it is doing and handle your input. This style of operation applies not just to graphical user interfaces but to any application where an operation must be performed urgently—shutting down the reactor in a nuclear power plant if it is getting too hot, for example.

To handle this type of application, the runtime has to provide two things: a means of indicating that something urgent has happened and a way of specifying the code that should be run when it happens. This is the purpose of events and delegates.

We start by looking at delegates.

### Declaring and Using Delegates

A delegate is a pointer to a method. You can call a method through a delegate by specifying the name of the delegate. When you invoke a delegate, the runtime actually executes the method to which the delegate refers. You can dynamically change the method that a delegate references so that code that calls a delegate might actually run a different method each time it executes. The best way to understand delegates is to see them in action, so let’s work through an example.

> **Note** If you are familiar with C++, a delegate is similar to a function pointer. However, delegates are type-safe; you can make a delegate refer to only a method that matches the signature of the delegate, and you cannot call a delegate that does not refer to a valid method.

## The Automated Factory Scenario

Suppose you are writing the control systems for an automated factory. The factory contains a large number of different machines, each performing distinct tasks in the production of the articles manufactured by the factory—shaping and folding metal sheets, welding sheets together, painting sheets, and so on. Each machine was built and installed by a specialist vendor. The machines are all computer-controlled, and each vendor has provided a set of APIs that you can use to control its machine. Your task is to integrate the different systems used by the machines into a single control program. One aspect on which you have decided to concentrate is to provide a means of shutting down all the machines, quickly if needed!

> **Note** The term API stands for application programming interface. It is a method, or set of methods, exposed by a piece of software that you can use to control that software. You can think of the Microsoft .NET Framework as a set of APIs because it provides methods that you can use to control the .NET common language runtime and the Microsoft Windows operating system.

Each machine has its own unique computer-controlled process (and API) for shutting down safely. These are summarized here:

```
StopFolding(); // Folding and shaping machine
FinishWelding(); // Welding machine
PaintOff(); // Painting machine
```

## Implementing the Factory Without Using Delegates

A simple approach to implementing the shutdown functionality in the control program is as follows:

```
class Controller
{
    // Fields representing the different machines
    private FoldingMachine folder;
    private WeldingMachine welder;
    private PaintingMachine painter;
    ...
    public void ShutDown()
    {
        folder.StopFolding();
        welder.FinishWelding();
        painter.PaintOff();
    }
} ...
```
