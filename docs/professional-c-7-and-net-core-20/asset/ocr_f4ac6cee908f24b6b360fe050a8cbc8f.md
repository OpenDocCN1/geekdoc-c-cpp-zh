![](bbox=[0.145, 0.092, 0.592, 0.412])

FIGURE 36-10

The next sample app makes use of binding to methods. The model used in the sample app is the Person class. This class doesn’t implement change notification, so it’s necessary to invoke the Update method in the bindings to see updated changes in the UI (code file CompiledBindingMethods/Models/Person.cs):

```
```csharp
public class Person
{
    public string GivenName { get; set; }
    public string Surname { get; set; }
}
```
```

Two Person objects are instantiated in the MainPage, and assigned to the properties Person1 and Person2 (code file CompiledBindingMethods/MainPage.xaml.cs):

```
```csharp
public MainPage()
{
    Person1 = new Person { GivenName = "Katharina", Surname = "Nagel" };
    Person2 = new Person { GivenName = "Stephanie", Surname = "Nagel" };
    this.InitializeComponent();
}
```
```

```
```csharp
public Person Person1 { get; set; }
public Person Person2 { get; set; }
```
```

Within the code-behind file, the method ToName converts a Person object to a string. Two different variants to convert a person object to a string are implemented: The first variant returns the given name before the surname; the second variant returns the surname before the given name with a comma in between. To choose between the variants, the second parameter of the ToName method accepts a Boolean input value to select one of the options (code file CompiledBindingMethods/MainPage.xaml.cs):

```
```csharp
public string ToName(Person p, bool firstLast)
{
    if (p == null) throw new ArgumentNullException(nameof(p));
    if (firstLast)
```
```