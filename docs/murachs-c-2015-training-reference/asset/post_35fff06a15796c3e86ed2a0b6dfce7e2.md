
## Examples of field declarations

```
private int quantity;       // A private field
public decimal Price;       // A public field
public readonly int Limit = 90; // A public read-only field
```

## A version of the Product class that uses public fields instead of properties

```
public class Product
{
    // Public fields
    public string Code;
    public string Description;
    public decimal Price;

    public Product()
    {
    }

    public Product(string code, string description, decimal price)
    {
        this.Code = code;
        this.Description = description;
        this.Price = price;
    }

    public string GetDisplayText(string sep)
    {
        return Code + sep + Price.ToString("c") + sep + Description;
    }
}
```

## Description

- A variable that’s defined at the class level within a class is called a field.
- A field can be a primitive data type, a class or structure from the .NET Framework, or a user-defined class or structure.
- You can use the private access modifier to prevent other classes from accessing a field. Then, the field can be accessed only from within the class.
- An instance variable is a field that’s defined in a class and is allocated when an object is instantiated. Each object instance has a separate copy of each instance variable.
- If you initialize an instance variable, the initialization will occur before the constructor for the class is executed. As a result, the constructor may assign a new value to the variable.
- You can create a read-only field by specifying the readonly keyword in the field’s declaration. Then, the field’s value can be retrieved, but it can’t be changed. You can set the value for a read-only field when you declare it or in the code for a constructor.
- A public field is a field that’s declared with the public access modifier. Public fields can be accessed by other classes within the application, much like properties. However, properties can have additional features that make them more useful than public fields.

### How to code properties

Figure 12-7 presents the syntax for coding a property. As you can see, a property declaration specifies both the type and name of the property. In addition, a property is typically declared with the public access modifier so it can be accessed by other classes.

Within the block that defines a property, you can include two blocks called accessors because they provide access to the property values. The get accessor is executed when a request to retrieve the property value is made, and the set accessor is executed when a request to set the property value is made. If both get and set accessors are included, the property is called a read/write property. If only a get accessor is included, the property is called a read-only property. You can also create a write-only property, which has just a set accessor, but that's uncommon.

In most cases, each property has a corresponding private instance variable that holds the property's value. In that case, the property should be declared with the same data type as the instance variable. It's also common to use the same name for the property and the instance variable, but to use Camel notation for the instance variable name (first word starts with a lowercase character, all words after that start with uppercase characters) and to use Pascal notation for the property name (each word starts with an uppercase character). For example, the name of the instance variable for the Code property is code. And a property named UnitPrice would have a corresponding instance variable named unitPrice.

Because a get accessor returns the value of the property, it typically ends with a return statement that provides that value. In the first property in this figure, for example, the return statement simply returns the value of the instance variable that holds the property value. The second property, however, illustrates that the get accessor can be more complicated than that. Here, the get accessor performs a calculation to determine the value that's returned.

The set accessor uses an implicit parameter named value to access the value to be assigned to the property. Typically, the set accessor simply assigns this value to the instance variable that stores the property's value. However, the set accessor can perform more complicated processing if necessary. For example, it could perform data validation.

## The syntax for coding a public property

```
public type PropertyName
{
    [get { get accessor code }]
    [set { set accessor code }]
}
```

## A read/write property

```
public string Code
{
    get { return code; }
    set { code = value; }
}
```

## A read-only property

```
public decimal DiscountAmount
{
    get
    {
        discountAmount = subtotal * discountPercent;
        return discountAmount;
    }
}
```

## A statement that sets a property value

```
product.Code = txtProductCode.Text;
```

## A statement that gets a property value

```
string code = product.Code;
```

## Description

- You use a *property* to get and set data values associated with an object. Typically, each property has a corresponding private instance variable that stores the property’s value.
- It’s common to use the same name for the property and the related instance variable, but to begin the property name with an uppercase letter and the instance variable name with a lowercase letter.
- You can code a *get accessor* to retrieve the value of the property. Often, the get accessor simply returns the value of the instance variable that stores the property’s value.
- You can code a *set accessor* to set the value of the property. Often, the set accessor simply assigns the value passed to it via the *value* keyword to the instance variable that stores the property’s value.
- A property that has both a get and a set accessor is called a *read/write property*. A property that has just a get accessor is called a *read-only property*. And a property that has just a set accessor is called a *write-only property*.

### How to code methods

Figure 12-8 shows you how to code the methods for a class. Because the basics of coding methods were presented in chapter 6, most of the information in this figure should be review for you. In fact, this figure only introduces two new techniques. The first is the use of the public access modifier on a method declaration, which makes the method available to other classes.

The second is the concept of overloading. When you overload a method, you code two or more methods with the same name, but with unique combinations of parameters. In other words, you code methods with unique signatures.

For a method signature to be unique, the method must have a different number of parameters than the other methods with the same name, or at least one of the parameters must have a different data type. Note that the names of the parameters aren't part of the signature. So using different names isn't enough to make the signatures unique. Also, the return type isn't part of the signature. As a result, you can't create two methods with the same name and parameters but different return types.

The purpose of overloading is to provide more than one way to invoke a given method. For example, this figure shows two versions of the GetDisplayText method. The first one is the one you saw in figure 12-3 that accepts a parameter named sep. The second one doesn't accept this parameter. Instead, it uses a comma and a space to separate the code, price, and description.

When you refer to an overloaded method, the number of arguments you specify and their types determine which version of the method is executed. The two statements in this figure that call the GetDisplayText method illustrate how this works. Because the first statement specifies an argument, it will cause the version of the GetDisplayText method that accepts a parameter to be executed. In contrast, the second statement doesn't specify an argument, so it will cause the version of the GetDisplayText method that doesn't accept a parameter to be executed.

In chapter 3, you learned that if you type the name of a method followed by a left parenthesis into the Code Editor, Visual Studio's IntelliSense feature displays a list of the method's parameters. You may not have realized, though, that if up and down arrows appear to the left of the argument list, it indicates that the method is overloaded. Then, you can click the up and down arrows or press the up and down arrow keys to move from one overloaded method to another.

This works with overloaded methods in user-defined classes as well. For example, the illustration in this figure shows how the IntelliSense feature displays the overloaded GetDisplayText methods. In this case, the method that accepts a parameter is displayed.
