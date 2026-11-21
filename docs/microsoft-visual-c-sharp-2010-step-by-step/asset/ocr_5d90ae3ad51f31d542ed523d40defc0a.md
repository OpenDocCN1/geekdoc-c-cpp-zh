| Property | Value |
|---|---|
| Name | status |
| Height | 23 |
| HorizontalAlignment | Stretch |
| Margin | 0, 0, 0, 0 |
| Style | {StaticResource bellRingersFontStyle} |
| VerticalAlignment | Bottom |
| Width | Auto |

These properties cause the status bar to occupy one line at the bottom of the form.

+   4. The Clear button is partly obscured by the status bar, so it needs to be moved. In the Properties window, change the Margin property for the Clear button to 313,378,0,0.

+   5. Display the MainWindow.xaml.cs file in the Code and Text Editor window.

+   6. Add the following using statement to the list at the top of the file:

```
using System.Windows.Threading;
```

+   7. In the saveData method, replace the statement that displays the message box with the code shown here in bold:

```
private void saveData(string fileName, Member member)
{
    using (StreamWriter writer = new StreamWriter(FileName))
    {
        ...
        Thread.Sleep(10000);
        Action action = new Action(() => {
            status.Items.Add("Member details saved");
        });
        this.Dispatcher.Invoke(action, DispatcherPriority.ApplicationIdle);
    }
}
```

The Invoke method of the Dispatcher object expects a request in the form of a Delegate parameter that references a method to run. However, Delegate is an abstract class. The Action class in the System namespace is a concrete implementation of the Delegate class, designed for referencing a method that takes no parameters and that does not return a result. (In other words, the method simply performs an action.)

![](bbox=[0.13, 0.79, 0.17, 0.84])

Note The Func<T> generic type that you met briefly in Chapter 20, “Querying In-Memory Data by Using Query Expressions,” is another implementation of the Delegate class. A Func<T> object references a method that returns an object of type T, and it is useful if you need to invoke a method that returns a value through a delegate.