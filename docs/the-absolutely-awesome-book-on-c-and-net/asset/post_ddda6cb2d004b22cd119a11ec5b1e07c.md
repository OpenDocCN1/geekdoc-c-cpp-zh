
```csharp
InternalDbSet<TEntity>>)
{
    throw new ArgumentException("Invalid query");
}

var queryCompiler = (IQueryCompiler)QueryCompilerField.
    GetValue(query.Provider);
var nodeTypeProvider = (INodeTypeProvider)NodeTypeProviderField.
    GetValue(queryCompiler);
var parser = (IQueryParser)CreateQueryParserMethod.
    Invoke(queryCompiler, new object[] { nodeTypeProvider });
var queryModel = parser.GetParsedQuery(query.Expression);
var database = DatabaseDependencies.GetValue(queryCompiler);
var queryCompilationContextFactory = (DatabaseDependencies)
    DatabaseDependenciesField.GetValue(database).
    QueryCompilationContextFactory;
var queryCompilationContext = queryCompilationContextFactory.
    Create(false);
var modelVisitor = (RelationalQueryModelVisitor)
    queryCompilationContext.CreateQueryModelVisitor();
modelVisitor.CreateQueryExecutor<TEntity>(queryModel);
var sql = modelVisitor.Queries.First().ToString();

return sql;
}
}
```

The code above worked flawlessly with the version 2.0.0 of EF Core. However, it didn't work anymore with the next minor release, i.e. version 2.1.0.

That's the danger of using reflection in such a way.

Because the code is accessing internal members, there's no guarantee that these won't change in a future version. Private members are usually private for a reason. They give developers the freedom to refactor the code without having to keep them intact as they should with public members.

Because private members are accessed with the help of literal strings passed to the reflection APIs, the compiler also can't verify whether these members are still there. The code above will compile just fine even with the latest version of EF Core. It will fail only at runtime when it won't find the missing private members which it wants to access.

With unit tests, the problem could at least be detected at build time when the tests would run and fail to access the requested members. But it would still require additional unplanned changes to the code in order to upgrade it to use the latest version of EF Core.

Unless such use of reflection achieves a critical functionality for an application, it should always be avoided as far as possible.

## Q76. When to create Custom Attributes and how to inspect them at runtime?

Attributes can be used to declaratively annotate a language construct (assembly, type or its member) with some additional information which can then be used by a different piece of code.

Many attributes are already a part of the Base Class Library (BCL), e.g. the ones used by different types of serialization. In addition to those, you're also allowed to create your own attributes which you can inspect at runtime using reflection.

For example, you can create an attribute for marking type properties as not nullable:

```csharp
[AttributeUsage(AttributeTargets.Property)]
public class NotNullableAttribute : Attribute
{
    public string ErrorMessage { get; set; } = "Null value is not allowed.";

    public NotNullableAttribute()
    { }

    public NotNullableAttribute(string errorMessage)
    {
        ErrorMessage = errorMessage;
    }
}
```

To act as an attribute, the class must derive from the System.Attribute class. To restrict this attribute to be allowed only on properties, I annotated it with the AttributeUsage attribute accordingly. I also added the option to modify the default validation error message.

By applying the attribute to properties of a type you can specify which properties aren't allowed to have a null value when the instance is validated:

```csharp
public class Person
{
    [NotNullable]
    public string FirstName { get; set; }

    [NotNullable("LastName is required.")]
    public string LastName { get; set; }
    public string MiddleName { get; set; }
}
```

For the LastName property, I specified a custom error message as a parameter which will map to the constructor parameter of the attribute class.

The key part is the code inspecting the attributes at runtime and performing the validation:

```csharp
public static class ValidationExtensions
{
    public static Dictionary<string, string> GetValidationErrors(this object instance)
    {
        var errors = new Dictionary<string, string>();

        var attributeType = typeof(NotNullableAttribute);
        var instanceType = instance.GetType();
        var properties = instanceType.GetProperties();

        foreach (var property in properties)
        {
            var attribute = (NotNullableAttribute)Attribute.GetCustomAttribute(property, attributeType);
            if (attribute != null)
            {
                var propertyValue = property.GetValue(instance);
                if (propertyValue == null)
                {
                    errors.Add(property.Name, attribute.ErrorMessage);
                }
            }
        }
        return errors;
    }
}
```

The validation method returns a dictionary of properties with validation errors and the corresponding error messages. I first use reflection to get the type of the instance being validated, and its properties. For every property, I then attempt to get the instance of my custom NotNullable attribute. If the property is annotated with this attribute, I check its value. If it's null, I read the error message (default or custom) from the attribute and add the error to the dictionary.

I implemented the method as an extension method which makes it convenient to use:

```csharp
var errors = person.GetValidationErrors();
```

To achieve the same functionality without custom attributes, I would have to add validation code to each class that needs to be validated. It would be a good idea to create an interface for that:

```csharp
public interface IValidatable
{
    Dictionary<string, string> GetValidationErrors();
}
```

Any types requiring validation would have to implement this interface:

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

Instead of just declaratively marking the relevant properties, I must now implement imperative code performing the validation and creating the dictionary with errors.

The final code invoking the imperative implementation of the validation will look identical to the one invoking the declarative attribute-based validation:

```csharp
var errors = person.GetValidationErrors();
```

Each approach has its own advantages and disadvantages.

For a set of predefined validation rules, the attribute-based approach is simpler to apply and maintain, at the level of types to be validated. There is some up-front work on preparing the attributes and the validation code for each rule. But in the end, there should be less code and less repeated code.

Because I must use reflection to inspect attributes, the performance won't be as good as with the second approach. Also, a dedicated GetValidationErrors method in each type that supports validation means more flexibility and makes it easier to implement complete custom validation logic for a specific type.

Which approach is better will depend on the individual scenario.

## SECTION IX

## C# 6 AND 7

## Q77. How has C# changed since its first version?

Although it's been over 15 years since the original release of C#, the language doesn't feel that old.

The reason being it has been regularly updated. Every two or three years, a new C# version was released with additional features. Since the release of C# 7.0 in the beginning of 2017, the cadence has further increased with minor language versions. Within a year's time, three new minor language versions (7.1, 7.2, 7.3) were released.

If we were to look at the code written for C# 1.0 in 2002, it would look much different from the code that we write today. Most of the differences result from using language constructs which didn't exist back then. However, along with language development, new classes were also added to the .NET framework which take advantage of the new language features. All of this makes the C# of today much more expressive and terser.

Let's take a trip into history with an overview of major language versions. For each one of them, we will take a closer look at the most important changes and compare the code that could be written after its release, to the one that had to be written earlier. By
