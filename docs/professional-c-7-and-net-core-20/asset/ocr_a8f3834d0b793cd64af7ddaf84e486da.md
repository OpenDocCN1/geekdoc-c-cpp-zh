A model binder is responsible for transferring the data from the HTTP POST request. A model binder implements the interface IModelBinder. By default, the FormCollectionModelBinder class is used to bind the input fields to the model. This binder supports primitive types, model classes (such as the Menu type), and collections implementing ICollection<T>, IList<T>, and IDictionary<TKey, TValue>.

In case not all the properties of the parameter type should be filled from the model binder, you can use the Bind attribute. With this attribute you can specify a list of property names that should be included with the binding.

You can also pass the input data to the model using an action method without parameters, as demonstrated by the next code snippet. Here, a new instance of the Menu class is created, and this instance is passed to the TryUpdateModelAsync method of the Controller base class. TryUpdateModelAsync returns false if the updated model is not in a valid state after the update:

```
[HttpPost]
public async Task<IActionResult> CreateMenuResult()
{
    var m = new Menu();
    bool updated = await TryUpdateModelAsync<Menu>(m);
    if (updated)
    {
        ViewBag.Info = $"Menu created: {m.Text}, Price: {m.Price}, * +
        $"{DateTime.Now}, category: {m.Category}";
        return View("Index");
    }
    else
    {
        return View("Error");
    }
}
```

# Annotations and Validation

You can add some annotations to the model type; the annotations are used when updating the data for validation. The namespace System.ComponentModel.DataAnnotations contains attribute types that can be used to specify some information for data on the client and can be used for validation.

With the following code snippet, the Menu type is changed with these added attributes:

```
public class Menu
{
    public int Id { get; set; }
    [Required, StringLength(60)]
    public string Text { get; set; }
    [Display(Name = "Price"), DisplayFormat(DataFormatString = "{0:C}")]
    public double Price { get; set; }
    [DataType(DataType.Date)]
    public DateTime Date { get; set; }
    [StringLength(10)]
    public string Category { get; set; }
}
```

Possible attribute types you can use for validation are CompareAttribute to compare different properties, CreditCardAttribute to verify a valid credit card number, EmailAddressAttribute to verify an e-mail address, EnumDataTypeAttribute to compare the input to enumeration values, and PhoneAttribute to verify a phone number.

You can also use other attributes to get values for display and error messages—for example, DataTypeAttribute and DisplayFormatAttribute.