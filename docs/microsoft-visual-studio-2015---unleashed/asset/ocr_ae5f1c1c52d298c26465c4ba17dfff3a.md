```
{
    private Meal _mealInstance;
    public Meal MealInstance
    {
        get { return _mealInstance; }
        set { _mealInstance = value; }
    }
    public MainPage()
    {
        this.InitializeComponent();
        this.NavigationCacheMode =
            NavigationCacheMode.Disabled;
        DataContext = App.ViewModel;
    }
    private void AddButton_Click(object sender,
        RoutedEventArgs e)
    {
        Meal newMeal = new Meal();
        newMeal.Date = DateTime.Today;
        newMeal.Parties = 1;
        newMeal.TipPercent = .20;
        newMeal.SubTotal = 50.00;
        App.ViewModel.Meals.Add(newMeal);
    }
    private void ButtonDownTip_Click(object
        sender,
        RoutedEventArgs e)
    {
        this.MealInstance.TipPercent =
            this.MealInstance.TipPercent - .05;
    }
    private void ButtonUpTip_Click(object sender,
        RoutedEventArgs e)
    {
        this.MealInstance.TipPercent =
            this.MealInstance.TipPercent + .05;
    }
    private void ButtonDownParties_Click(object
        sender,
        RoutedEventArgs e)
    {
        this.MealInstance.Parties =
            this.MealInstance.Parties - 1;
    }
    private void ButtonUpParties_Click(object
        sender,
        RoutedEventArgs e)
```