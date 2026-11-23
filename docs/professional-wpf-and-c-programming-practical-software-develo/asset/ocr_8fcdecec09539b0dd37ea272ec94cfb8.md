![](bbox=[0.29, 0.09, 0.73, 0.41])

WPF supplies a set of common routed commands spread across several classes: MediaCommands, ApplicationCommands, NavigationCommands, ComponentCommands, and EditingCommands.

> Note: the links below are provided for further information of Commands definition: https://docs.microsoft.com/en-us/dotnet/api/system.windows.input.applicationcommands?v=netframework-4.8

The simplest way to use a command in WPF is to use a predefined RoutedCommand from one of the command library classes; use a control that has native support for handling of the command; and use other control that has native support for invoking a command.