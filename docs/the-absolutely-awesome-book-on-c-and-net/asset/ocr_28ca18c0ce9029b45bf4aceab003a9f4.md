```
```csharp
public class ValidatablePerson : IValidatable
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string MiddleName { get; set; }

    public Dictionary<string, string> GetValidationErrors()
    {
        var errors = new Dictionary<string, string>();

        if (FirstName == null)
        {
            errors.Add(nameof(FirstName), "Null value is not allowed.");
        }
        if (LastName == null)
        {
            errors.Add(nameof(LastName), "LastName is required.");
        }

        return errors;
    }
}
```
```

Instead of just declaratively marking the relevant properties, I must now implement imperative code performing the validation and creating the dictionary with errors.

The final code invoking the imperative implementation of the validation will look identical to the one invoking the declarative attribute-based validation:

```
```csharp
var errors = person.GetValidationErrors();
```
```

Each approach has its own advantages and disadvantages.

For a set of predefined validation rules, the attribute-based approach is simpler to apply and maintain, at the level of types to be validated. There is some up-front work on preparing the attributes and the validation code for each rule. But in the end, there should be less code and less repeated code.