# The code for the Product class

```
```cpp
public ref class Product
{
private: String^ code;
private: String^ description;
private: double price;

public: Product()
{
}

public: Product(String^ code, String^ description, double price)
{
    this->Code = code;
    this->Description = description;
    this->Price = price;
}

public: property String^ Code
{
    String^ get()
    {
        return code;
    }
    void set(String^ value)
    {
        code = value;
    }
}

public: property String^ Description
{
    String^ get()
    {
        return description;
    }
    void set(String^ value)
    {
        description = value;
    }
}

public: property double Price
{
    double get()
    {
        return price;
    }
    void set(double value)
    {
        price = value;
    }
}

public: virtual String^ GetDisplayText(String^ sep)
{
    return code + sep + price.ToString("c") + sep + description;
}
};
```
```