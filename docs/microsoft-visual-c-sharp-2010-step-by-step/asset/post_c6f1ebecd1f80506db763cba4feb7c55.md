
You can call the method by invoking the delegate, like this:

```csharp
public void Shutdown()
{
    this.stopMachinery();
    ...
}
```

You use the same syntax to invoke a delegate as you use to make a method call. If the method that the delegate refers to takes any parameters, you should specify them at this time, between parentheses.

> **Note** If you attempt to invoke a delegate that is uninitialized and does not refer to any methods, you will get a NullReferenceException.

The principal advantage of using a delegate is that it can refer to more than one method; you simply use the += operator to add methods to the delegate, like this:

```csharp
public Controller()
{
    this.stopMachinery += folder.StopFolding;
    this.stopMachinery += welder.FinishWelding;
    this.stopMachinery += painter.PaintOff;
}
```

Invoking this.stopMachinery() in the Shutdown method of the Controller class automatically calls each of the methods in turn. The Shutdown method does not need to know how many machines there are or what the method names are.

You can remove a method from a delegate by using the -= compound assignment operator:

```csharp
this.stopMachinery -= folder.StopFolding;
```

The current scheme adds the machine methods to the delegate in the Controller constructor. To make the Controller class totally independent of the various machines, you need to make stopMachineryDelegate type public and supply a means of enabling classes outside Controller to add methods to the delegate. You have several options:

- Make the delegate variable, stopMachinery, public:

```csharp
public stopMachineryDelegate stopMachinery;
```

- Keep the stopMachinery delegate variable private, but provide a read/write property to provide access to it:

```csharp
public delegate void stopMachineryDelegate();
...
public stopMachineryDelegate StopMachinery
{
    get
    {
        return this.stopMachinery;
    }
    set
    {
        this.stopMachinery = value;
    }
}
```

- Provide complete encapsulation by implementing separate Add and Remove methods. The Add method takes a method as a parameter and adds it to the delegate, while the Remove method removes the specified method from the delegate (notice that you specify a method as a parameter by using a delegate type):

```csharp
public void Add(stopMachineryDelegate stopMethod)
{
    this.stopMachinery += stopMethod;
}
public void Remove(stopMachineryDelegate stopMethod)
{
    this.stopMachinery -= stopMethod;
}
```

If you are an object-oriented purist, you will probably opt for the Add/Remove approach. However, the others are viable alternatives that are frequently used, which is why they are shown here.

Whichever technique you choose, you should remove the code that adds the machine methods to the delegate from the Controller constructor. You can then instantiate a Controller and objects representing the other machines like this (this example uses the Add/Remove approach):

```csharp
Controller control = new Controller();
FoldingMachine folder = new FoldingMachine();
WeldingMachine welder = new WeldingMachine();
PaintingMachine painter = new PaintingMachine();
...
control.Add(folder.StopFolding);
control.Add(painter.PaintOff);
...
control.Shutdown();
...
```

## Using Delegates

In the following exercise, you will complete an application that implements a world clock. The application contains a WPF form that displays the local time, as well as the current time in London, New York, and Tokyo. Each of the displays is controlled by a clock object. Each of the clocks are implemented differently, to simulate the earlier scenario of controlling a set of independent machines operating in a factory. However, each clock exposes a pair of methods that enable you to start and stop the clock. When you start a clock, its display is updated every second with the time. When you stop a clock, the display is no longer updated. You will add functionality to the application that starts and stops the clocks by using delegates.

## Complete the World Clock application

- 1. Start Microsoft Visual Studio 2010 if it is not already running.

- 2. Open the clock project located in the \Microsoft Press\Visual CSharp Step By Step\ Chapter 17\Clock folder in your Documents folder.

- 3. On the Debug menu, click Start Without Debugging.

The project builds and runs. A form appears, displaying the local time as well as the times in London, New York, and Tokyo. The clock displays the current times as “00:00:00”.

- 4. Click Start to start the clocks.

Nothing happens. The Start method has not been written yet, and the Stop button is disabled by default. Your task is to implement the code behind these buttons.

- 5. Close the form, and return to the Visual Studio 2010 environment.

- 6. Examine the list of files in Solution Explorer. The project contains a number of files, including AmericanClock.cs, EuropeanClock.cs, JapaneseClock.cs, and LocalClock.cs. These files contain the classes that implement the different clocks. You don't need to be concerned with how these clocks work just yet (although you are welcome to examine the code). However, the key information that you need is the names of the methods that start and stop each type of clock. The following list summarizes them by clock type (they are all very similar):

- AmericanClock. The start method is called StartAmericanClock, and the stop method is called StopAmericanClock. Neither method takes any parameters, and both methods have a void return type.

- EuropeanClock. The start method is called StartEuropeanClock, and the stop method is called StopEuropeanClock. Neither method takes any parameters, and both methods have a void return type.

- JapaneseClock. The start method is called StartJapaneseClock, and the stop method is called StopJapaneseClock. Neither method takes any parameters, and both methods have a void return type.

- LocalClock. The start method is called StartLocalClock, and the stop method is called StopLocalClock. Neither method takes any parameters, and both methods have a void return type.

- 7. Open the ClockWindow.xaml.cs file in the Code and Text Editor window. This is the code for the WPF form, and it looks like this:

```csharp
public partial class ClockWindow : Window
{
    private LocalClock localClock = null;
    private EuropeanClock londonClock = null;
    private AmericanClock newYorkClock = null;
    private JapaneseClock tokyoClock = null;

    public ClockWindow()
    {
        InitializeComponent();
        localClock = new LocalClock(localTimeDisplay);
        londonClock = new EuropeanClock(londonTimeDisplay);
        newYorkClock = new AmericanClock(newYorkTimeDisplay);
        tokyoClock = new JapaneseClock(tokyoTimeDisplay);
    }

    private void startClick(object sender, RoutedEventArgs e)
    {
    }

    private void stopClick(object sender, RoutedEventArgs e)
    {
    }
}
```

The four private fields represent the four clock objects used by the application. The constructor initializes each of these clock objects. The parameter to the constructor in each case specifies the text field on the form that the clock object will update when it starts running. The startClick method runs when the user clicks the Start button on the form, and its purpose is to start each of the clocks. Similarly, the stopClick method runs when the user clicks the Stop button and is intended to stop the clocks. You can see that both of these methods are currently empty.

A naive approach would simply be to call the appropriate start methods for each clock in the startClick method and the stop methods for each clock in the stopClick method. However, as you saw earlier in this chapter, that approach ties the application very closely to the way in which each clock is implemented and is not very extensible. Instead, you are going to create a Controller object to start and stop the clocks, and you will use a pair of delegates to specify the methods that the Controller object should use.

- 8. On the Project menu, click Add Class. In the Add New Item - Delegates dialog box, in the Name text box, type Controller.cs and then click Add.

Visual Studio creates the Controller class and displays the Controller.cs file in the Code and Text Editor window.
