# The syntax for coding a public property

```
public type PropertyName
{
    [get { get accessor code }]
    [set { set accessor code }]
}
```

# A read/write property

```
public string Code
{
    get { return code; }
    set { code = value; }
}
```

# A read-only property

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

# An auto-implemented property

```
public string Code { get; set; }
```

# A statement that sets a property value

```
product.Code = txtProductCode.Text;
```

# A statement that gets a property value

```
string code = product.Code;
```

# Description

+   - You use a property to get and set data values associated with an object. Typically, each property has a corresponding private instance variable that stores the property's value.
+   - It's common to use the same name for the variable and the related instance variable, but to begin the property name with an uppercase letter and the instance variable name with a lowercase letter.
+   - You can use a get accessor to retrieve the value of the property. Often, the get accessor simply returns the value of the instance variable that stores the property's value.
+   - You can use a set accessor to set the value of the property. Often, the set accessor simply assigns the value passed to it via the value keyword to the instance variable that stores the property's value.
+   - If no additional code is required in the get and set accessors, you can create an auto-implemented property. Then, a corresponding private instance variable is created automatically, and that variable is only accessible through the property.
+   - A property that has both a get and a set accessor is called a read/write property. A property that has just a get accessor is called a read-only property. And a property that has just a set accessor is called a write-only property.