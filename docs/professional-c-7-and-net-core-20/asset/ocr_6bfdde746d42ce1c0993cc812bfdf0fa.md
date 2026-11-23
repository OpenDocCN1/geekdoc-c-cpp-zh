To map the commands to methods, the RelayCommand class is defined in the Framework library.

RelayCommand defines two constructors, where a delegate can be passed for the method that should be invoked via the command, and another delegate defines whether the command is available (code file Framework/RelayCommand.cs):

```
```csharp
public class RelayCommand : ICommand
{
    private readonly Action _execute;
    private readonly Func<bool> _canExecute;

    public RelayCommand(Action execute, Func<bool> canExecute)
    {
        _execute = execute ?? throw new ArgumentNullException(nameof(execute));
        _canExecute = canExecute;
    }

    public RelayCommand(Action execute)
        : this(execute, null)
    { }

    public event EventHandler CanExecuteChanged;

    public bool CanExecute(object parameter) => _canExecute?.Invoke() ?? true;

    public void Execute(object parameter) => _execute();
}
```
```

The constructor of the EditableItemViewModel creates new RelayCommand objects and assigns the previously shown methods BeginEdit, CancelEdit, and EndEdit on execution of the commands. All these commands also specify a check whether the command is available by using the IsReadMode and IsEditMode properties. When the IsEditMode property changes, the CanExecuteChanged event of the command is fired to update the command accordingly (code file Framework/ViewModels/EditableItemViewModel.cs):

```
```csharp
public abstract class EditableItemViewModel<TItem> : ItemViewModel<TItem>,
    IEditableObject
    where TItem : class
{
    private readonly IItemsService<TItem> _itemsService;

    public EditableItemViewModel(IItemsService<TItem> itemsService)
    {
        _itemsService = itemsService;
        Item = _itemsService.SelectedItem;

        EditCommand = new RelayCommand(BeginEdit, () => IsReadMode);
        CancelCommand = new RelayCommand(CancelEdit, () => IsEditMode);
        SaveCommand = new RelayCommand(EndEdit, () => IsEditMode);
    }

    public RelayCommand EditCommand { get; }
    public RelayCommand CancelCommand { get; }
    public RelayCommand SaveCommand { get; }

    //...

    public bool IsEditMode
    {
        get => _isEditMode;
        set
        {
            if (Set(ref _isEditMode, value))
```
```