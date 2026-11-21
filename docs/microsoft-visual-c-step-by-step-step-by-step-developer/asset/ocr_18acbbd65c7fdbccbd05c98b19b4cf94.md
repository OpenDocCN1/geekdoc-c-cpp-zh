# Adding commands to a ViewModel

The XAML markup that binds the action of a control to a command requires that commands exposed by a ViewModel implement the ICommand interface. This interface defines the following items:

+   CanExecute This method returns a Boolean value indicating whether the command can run. Using this method, a ViewModel can enable or disable a command depending on the context. For example, a command that fetches the next customer from a list should be able to run only if there’s a next customer to fetch; if there are no more customers, the command should be disabled.

+   Execute This method runs when the command is invoked.

+   CanExecuteChanged This event is triggered when the state of the ViewModel changes. Under these circumstances, commands that could previously run might now be disabled and vice versa. For example, if the UI invokes a command that fetches the next customer from a list, and if that customer is the last customer, then subsequent calls to CanExecute should return false. In these circumstances, the CanExecuteChanged event should fire to indicate that the command has been disabled.

In the next exercise, you'll create a generic class that implements the ICommand interface.

# To implement the Command class

+   1. In Visual Studio, right-click the Customers project, point to Add, and then select Class.

+   2. In the Add New Item – Customers dialog, select the Class template. In the Name box, type Command.cs, and then select Add.

+   3. In the Code and Text Editor window displaying the Command.cs file, add the following using directive to the list at the top of the file:
+   
+   using System.Windows.Input;
+   
+   The ICommand interface is defined in this namespace.

+   4. Make the Command class public and specify that it implements the ICommand interface, as follows in bold:
+   
+   public class Command : ICommand
+   {
+   }

+   5. Add the following private fields to the Command class:
+   
+   public class Command : ICommand
+   {
+       private Action methodToExecute = null;
+       private Func<bool> methodToDetectCanExecute = null;
+   }