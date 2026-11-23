```
SetProperty(ref enableRequest, value);

}

private void SetProperty<T>(ref T field, T value,
    [CallerMemberName] string propertyName = "")
{
    if (!EqualityComparer<T>.Default.Equals(field, value))
    {
        field = value;
        var handler = PropertyChanged;
        if (handler != null)
        {
            handler(this, new PropertyChangedEventArgs(propertyName));
        }
    }
}
public event PropertyChangedEventHandler PropertyChanged;
}
```

> **NOTE** Implementation of the interface INotifyPropertyChanged makes use of the attribute CallerMemberNameAttribute. This attribute is explained in Chapter 16, “Errors and Exceptions.”

An instance of the class QuoteInformation is assigned to the DataContext of the Window class QuoteClientWindow to allow direct data binding to it (code file QuoteClient/MainWindow.xaml.cs):

```
using System;
using System.Net.Sockets;
using System.Text;
using System.Windows;
using System.Windows.Input;

namespace Wrox.ProCSharp.WinServices
{
    public partial class QuoteClientWindow : Window
    {
        private QuoteInformation quoteInfo = new QuoteInformation();

        public QuoteClientWindow()
        {
            InitializeComponent();
            this.DataContext = quoteInfo;
        }
    }
}
```

You can configure server and port information to connect to the server from the Settings tab inside the properties of the project (see Figure 27-5). Here, you can define default values for the ServerName and PortNumber settings. With the Scope set to User, the settings can be placed in user-specific configuration files, so every user of the application can have different settings. This Settings feature of Visual Studio also creates a Settings class so that the settings can be read and written with a strongly typed class.