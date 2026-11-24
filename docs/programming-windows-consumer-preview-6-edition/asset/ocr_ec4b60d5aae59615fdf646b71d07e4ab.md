# The DelegateCommand Class

Let's rewrite the SimpleKeypad application from Chapter 5 so that it uses a View Model to accumulate the keystrokes and generate a formatted text string. Besides implementing the INotifyPropertyChanged interface (via the BindableBase class), the View Model will also process commands from all the buttons in the keypad. There will be no more Click handlers.

Here's the problem: For the View Model to process button commands, it must have one or more properties of type ICommand, which means that we need one or more classes that implement the ICommand interface. To implement ICommand, these classes must contain Execute and CanExecute methods and the CanExecuteChanged event. Yet, the bodies of these methods undoubtedly need to interact with the other parts of the View Model.

The solution is to define all the Execute and CanExecute methods in the View Model class but with different and unique names. Then, a special class can be defined that implements ICommand but that actually calls the methods in the View Model.

This special class is often named DelegateCommand, and if you search around, you'll find several somewhat different implementations of this class, including one in Microsoft's Prism framework, which helps developers implement MVVM in Windows Presentation Foundation (WPF) and Silverlight. The version here is my variation.

DelegateCommand implements the ICommand interface, which means it has Execute and CanExecute methods and the CanExecuteChanged event, but it turns out that DelegateCommand also needs another method to fire the CanExecuteChanged event. Let's call this additional method RaiseCanExecuteChanged. The first job is to define an interface that implements ICommand but that includes this additional method:

Project: KeypadWithViewModel | File: IDelegateCommand.cs

```
using System.Windows.Input;

namespace KeypadWithViewModel
{
    public interface IDelegateCommand : ICommand
    {
        void RaiseCanExecuteChanged();
    }
}
```

Simple enough. The DelegateCommand class implements the IDelegateCommand interface and makes use of a couple simple (but useful) delegates defined in the System namespace. The Action<object> delegate represents a method with a single object argument and a void return value; not coincidentally, this is the signature of the Execute method. The Func<object, bool> delegate represents a method with an object argument that returns a bool; this is the signature of the CanExecute method. DelegateCommand defines two fields of these types for storing methods with these signatures: