![](bbox=[0.12, 0.09, 0.88, 0.43])

# FIGURE 6-11

On the Build tab, the DEBUG and TRACE compilation constants can be enabled. Alternatively, you can easily define your own constants by specifying them in the Conditional compilation symbols textbox. The value of these constants can be queried from code at compile time. For example, the DEBUG constant can be queried as follows:

# C#

```
#if(DEBUG)
    MessageBox.Show("The debug constant is defined");
#endif
```

# VB

```
#If DEBUG Then
    MessageBox.Show("The debug constant is defined")
#End If
```

The compilation constants are defined on the Advanced Build Settings dialog, which can be displayed by clicking the Advanced button at the bottom right of the Build tab.

The Configuration drop-down selector at the top of the tab page allows different build settings for the Debug and Release build configuration.