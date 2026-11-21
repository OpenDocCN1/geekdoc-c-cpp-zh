```
```csharp
using System.Windows.Documents;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Imaging;
using System.Windows.Navigation;
using System.Windows.Shapes;

namespace WPFHello
{
    /// <summary>
    /// Interaction logic for MainWindow.xaml
    /// </summary>
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
        }
    }
}
```
```

In addition to a good number of using statements bringing into scope some namespaces that most WPF applications use, the file contains the definition of a class called MainWindow but not much else. There is a little bit of code for the MainWindow class known as a constructor that calls a method called InitializeComponent, but that is all. (A constructor is a special method with the same name as the class. It is executed when an instance of the class is created and can contain code to initialize the instance. You will learn about constructors in Chapter 7.) In fact, the application contains a lot more code, but most of it is generated automatically based on the XAML description of the form, and it is hidden from you. This hidden code performs operations such as creating and displaying the form, and creating and positioning the various controls on the form.

The purpose of the code that you can see in this class is so that you can add your own methods to handle the logic for your application, such as determining what happens when the user clicks the OK button.

![](bbox=[0.13, 0.74, 0.16, 0.79])

**Tip** You can also display the C# code file for a WPF form by right-clicking anywhere in the Design View window and then clicking View Code.

At this point, you might be wondering where the Main method is and how the form gets displayed when the application runs; remember that Main defines the point at which the program starts. In Solution Explorer, you should notice another source file called App.xaml. If you double-click this file, the XAML description of this item appears. One property in the