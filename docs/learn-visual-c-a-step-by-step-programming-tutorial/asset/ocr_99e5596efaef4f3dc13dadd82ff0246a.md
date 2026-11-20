# Adding New Properties to a Control

Many times, when creating new controls, you also want to define new properties for the control. To make the NumericTextBox control as general as possible, we want the user to be able to determine if they want decimal inputs and/or negative inputs.

We will define two Boolean (bool type) properties to allow these selections. If the property HasDecimal is True, a decimal point is allowed in the input; if False, no decimal point is allowed. If the property HasNegative is True, a minus sign is allowed; if False, no minus sign entry is allowed. Let's modify the NumericTextBox class to allow setting and retrieving the values of these properties.

Return to the NumericTextBox project. Open the code window. Define two local bool type variables to represent the HasDecimal and HasNegative properties. And, establish the get and set methods. Add this code to the class to get/set the properties: private bool hasDecimal;

```
public bool HasDecimal
{
    get
    {
        return hasDecimal;
    }
    set
    {
        hasDecimal = value;
    }
}
private bool hasNegative;
public bool HasNegative
{
    get
    {
        return hasNegative;
    }
    set
    {
        hasNegative = value;
    }
}
```

We also need to initialize the two new properties in the constructor code (add the two shaded lines): public NumericTextBox()

```
{
```