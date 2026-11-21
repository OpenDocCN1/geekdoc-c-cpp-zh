```
private static ViewModel.MainViewModel viewModel = null;

/// <summary>
/// A static ViewModel used by the views to bind against.
/// </summary>
/// <returns>The MainViewModel object.</returns>
public static ViewModel.MainViewModel ViewModel
{
    get
    {
        //Delay creation of the view model until necessary
        if (viewModel == null)
            viewModel = new ViewModel.MainViewModel();

        return viewModel;
    }
}
```