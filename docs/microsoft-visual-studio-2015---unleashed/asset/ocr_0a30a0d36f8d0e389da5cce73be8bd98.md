```
```csharp
private ObservableCollection<Meal> _meals;

public ObservableCollection<Meal> Meals
{
    get { return _meals; }
    set
    {
        _meals = value;
        NotifyPropertyChanged("Meals");
    }
}
```
```