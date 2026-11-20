The output is similar to that from the first example. This output is produced by the following line:

```
Console::WriteLine(L'Hello World');
```

This uses a .NET library function to write information between the double quotes to the command line, so this is the CLR equivalent of the native C++ statement that you added to Ex1_01:

```
std::cout << "Hello world\n";
```

What the CLR statement does is more immediately apparent than what the native C++ statement does.

# Setting Options in Visual C++ 2010

Two sets of options are available. You can set options that apply to the tools provided by Visual C++ 2010, which apply in every project context. You also can set options that are specific to a project, and that determine how the project code is to be processed when it is compiled and linked. Options that apply to every project are set through the Options dialog box that's displayed when you select Tools -> Options from the main menu. You used this dialog earlier to change the code indenting used by the editor. The Options dialog box is shown in Figure 1-17.

![](bbox=[0.15, 0.545, 0.75, 0.825])

FIGURE 1-17

Clicking the [unfilled] symbol for any of the items in the left pane displays a list of subtopics. Figure 1-17 shows the options for the General subtopic under Projects and Solutions. The right pane displays the options you can set for the topic you have selected in the left pane. You should concern