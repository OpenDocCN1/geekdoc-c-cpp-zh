# A class that contains static members

```
public ref class Validator
{
    private: static String^ title = "Entry Error";

    public: static property String^ Title
    {
        String^ get()
        {
            return title;
        }
        void set(String^ value)
        {
            title = value;
        }
    }

    public: static bool IsPresent(TextBox^ textBox)
    {
        if (textBox->Text == "")
        {
            MessageBox::Show(textBox->Tag + " is a required field.", Title);
            textBox->Focus();
            return false;
        }
        return true;
    }
};
```

# Code that uses static members

```
if ( Validator::IsPresent(txtCode) &&
    Validator::IsPresent(txtDescription) &&
    Validator::IsPresent(txtPrice) )
{
    isValidData = true;
}
else
{
    isValidData = false;
}
```

# Description

+   - A static member is a field, property, or method that can be accessed without creating an instance of the class. To define a static member, you use the static keyword.
+   - Static properties and methods can refer only to other static members or to variables declared within the property or method.
+   - If an initial value is assigned to a field when the field is declared, the field must be defined as static.
+   - When you create an object from a class, you do not refer to a static member through the object. Instead, you refer to a static member through the name of the class.