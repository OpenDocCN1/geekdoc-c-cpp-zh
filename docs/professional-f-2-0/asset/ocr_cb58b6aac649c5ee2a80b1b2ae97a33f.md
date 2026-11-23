![](bbox=[0.1, 0.11, 0.87, 0.52])

FIGURE 22-6

Expression Blend 3 is targeted at Visual Studio 2008 and Silverlight 3 development and design. Expression Blend 4 is targeted at Visual Studio 2010 and Silverlight 4 development and design. When both developers and designers can work on the same files at the same time, there is more opportunity to work together and provide rapid feedback and development cycles. If a developer is also doing design work, both tools can be used together at the same time on the same solution. When switching between Visual Studio and Expression Blend, each tool prompts when the other updates. This prompt can be suppressed in Visual Studio under Tools -> Options so that Visual Studio automatically detects and updates the display without nagging dialogs. There is no such setting in Expression Blend. But if Expression Blend is used for XAML modification and Visual Studio is used for writing F# code, then the two work together quite nicely when used in concert.

# DATA BINDING

Data binding in Silverlight (as with WPF) can be done declaratively using XAML or programmatically using the Binding class.

# Design Time Data Binding

One nice aspect of Silverlight is the ability to bind data at design time. This can be helpful for designers to understand what the application looks like with sample data. To bind chart data at