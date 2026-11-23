+   - The first is to start from the ground up and implement the ICommand interface.
+   - The second way, and the more common approach, is to create a RoutedCommand or a RoutedUICommand.

Some desktop app enables the user printing what they see on screen, and here is new window shows how to control Export button after clicking the Display button.

![](bbox=[0.168, 0.285, 0.875, 0.582])

As mention of CommandBinding in above, to bind a command of a button you need to bind a property that is a register of an ApplicationCommands, and a Command is composed by Execute, CanExecute and EventHandler.

> > Note: The links below are provided for further information of Custom Commands definition: https://docs.microsoft.com/en-us/dotnet/framework/wpf/advanced/commanding-overview?view=netframework-4.8#creating_commands

# ## 4.1 ICommand Interface

Start a simple implementation of ICommand, you can create the new class and name is ExportCommand then use an intelligent unity in Visual Studio to generate default event handler as following example.