To show an example of MVVM implementation, we will create a new MAUI project by executing the following command:

```
dotnet new maui -o MvvmMauiApp
```

We will then place MainPageViewModel.cs file into the project folder and populate it with the following content:

```
namespace MvvmMauiApp
{
    public class MainPageViewModel
    {
        public int IncrementBy { get; set; } = 1;
    }
}
```

Basically, we are building an app that has similar logic to what we had before. But this time, our increment value will be inside the view model, which will bind directly to the control in the UI. To make it work, we will need to insert the ViewModel into the constructor of our MainPage class. We will then map this ViewModel to the BindingContext property shown as follows:

```
namespace MvvmMauiApp;
public partial class MainPage : ContentPage
{
    int count = 0;
    public MainPage(MainPageViewModel viewModel)
    {
        BindingContext = viewModel;
        InitializeComponent();
    }
    private void OnCounterClicked(object sender, EventArgs e)
    {
        count += ((MainPageViewModel)BindingContext).IncrementBy;
        if (count == 1)
            CounterBtn.Text = $"Clicked {count} time";
        else
            CounterBtn.Text = $"Clicked {count} times";
    }
}
```