# An indexer that checks the range and throws an argument exception

```
public: property Product^ default[int]
{
    Product^ get(int i)
    {
        if (i < 0 || i >= products->Count)
        {
            throw gcnew ArgumentOutOfRangeException(i.ToString());
        }
        return products[i];
    }
    ...
}
```

# An indexer that validates data and throws an argument exception

```
public: property Product^ default[String^]
{
    Product^ get(String^ code)
    {
        if (code->Length > 4)
        {
            throw gcnew ArgumentException(
            "Maximum length of Code is 4 characters.");
        }
        for each (Product^ p in products)
        {
            if (p->Code == code)
            return p;
        }
        return nullptr;
    }
}
```

# Three argument exceptions

| Exception | Description |
| :--- | :--- |
| ArgumentOutOfRangeException(message) | Use when the value is outside the acceptable range of values. |
| ArgumentNullException(message) | Use when the value is null and a null value is not allowed. |
| ArgumentException(message) | Use when the value is invalid for any other reason. |

# An if statement that validates data before setting a property value

```
Product^ p = nullptr;
if (txtCode->Text->Length <= 4)
p = products[txtCode->Text];
```

# Description

+   - If a class detects an invalid argument, it should throw one of the three argument exceptions with a message argument that describes the error.
+   - All of the argument exceptions are part of the System namespace.

Figure 13-4 How to throw an argument exception