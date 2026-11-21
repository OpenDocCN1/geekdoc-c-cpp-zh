# A class that implements the IComparable<> interface

```
public ref class Product : IComparable<Product^>
{
    public: String^ Code;
    public: String^ Description;
    public: double Price;

    public: Product(String^ Code, String^ Description, double Price)
    {
        this->Code = Code;
        this->Description = Description;
        this->Price = Price;
    }

    public: virtual int CompareTo(Product^ other)
    {
        return this->Code->CompareTo(other->Code);
    }
};
```

# Values that can be returned by the CompareTo method

| Value | Meaning |
| --- | --- |
| -1 | The current element is less than the compare element. |
| 0 | The current element is equal to the compare element. |
| 1 | The current element is greater than the compare element. |

# Code that uses the class

```
Product^ p1 = gcnew Product("VB08", "Murach's Visual Basic 2008", 54.50);
Product^ p2 = gcnew Product("C#08", "Murach's C# 2008", 54.50);
int compareValue = p1->CompareTo(p2);
if (compareValue > 0)
    MessageBox::Show("p1 is greater than p2", "IComparable<> Interface");
else if (compareValue < 0)
    MessageBox::Show("p1 is less than p2", "IComparable<> Interface");
else if (compareValue == 0)
    MessageBox::Show("p1 is equal to p2", "IComparable<> Interface");
```

# The resulting dialog box

![](bbox=[0.12, 0.69, 0.28, 0.79])

# Description

+   * Since the IComparable<> interface is a generic interface, you can use angle brackets after the IComparable<> interface to identify the type of the objects that are being compared.
+   * To implement the IComparable<> interface, you must implement the CompareTo method. This method returns an int value that determines if the current element is less than, equal to, or greater than the element that's passed as a parameter of the method.