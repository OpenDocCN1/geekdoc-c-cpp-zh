```
//...
public bool IsEditMode;
public bool IsReadOnly => !IsEditMode;
public bool IsEditMode
{
    get => _isEditMode;
    set
    {
        if (Set(ref _isEditMode, value))
        {
            OnPropertyChanged(nameof(IsReadMode));
            //...
        }
    }
}

private TItem _editItem;
public TItem EditItem
{
    get => _editItem ?? ? Item;
    set => Set(ref _editItem, value);
//...
}
```

# Using IEditableObject

An interface that defines methods to change an object between different edit states is the interface IEditableObject. This interface is defined in the namespace System.ComponentModel. IEditableObject defines the methods BeginEdit, CancelEdit, and EndEdit. BeginEdit is invoked to change the item from the read mode to the edit mode. CancelEdit cancels the edit and switches back to read mode. EndEdit is for a successful end of the edit mode, and thus needs to save the data. The EditableItemViewModel class implements the methods of this interface by switching the edit mode, creating a copy of the item, and saving the state. This view model class is a generic one and doesn’t know what should be done for copying and saving the item. Copying would be possible by using binary serialization. However, not all objects support binary serialization. Instead, the implementation is forwarded to the class that derives from EditableItemViewModel, similar to the save method OnSaveAsync. OnSaveAsync and CreateCopy are defined as abstract methods, and thus need to be implemented by the derived class. Another method is defined to be invoked at the end of CancelEdit and EndEdit: OnEndEditAsync. This method can be implemented by a derived class, but it’s not necessary to do. That’s why the method is declared virtual with an empty body (code file Framework/ViewModels/EditableItemViewModel.cs):

```
public virtual void BeginEdit()
{
    IsEditMode = true;
    TItem itemCopy = CreateCopy(Item);
    if (itemCopy != null)
    {
        EditItem = itemCopy;
    }
}

public async virtual void CancelEdit()
{
    IsEditMode = false;
    EditItem = default(TItem);
    await ItemService.RefreshAsync();
    await OnEndEditAsync();
}

public async virtual void EndEdit()
```