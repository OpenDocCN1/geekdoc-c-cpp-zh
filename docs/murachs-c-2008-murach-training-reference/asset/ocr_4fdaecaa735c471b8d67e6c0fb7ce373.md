# The code for the Book class

```
public ref class Book : Product
{
    private: String^ author;

    public: Book()
    {
    }

    public: Book(String^ code, String^ description, String^ author,
        double price) : Product(code, description, price)
    {
        this->Author = author;
    }

    public: property String^ Author
    {
        String^ get()
        {
            return author;
        }
        void set(String^ value)
        {
            author = value;
        }
    }

    public: virtual String^ GetDisplayText(String^ sep) override
    {
        return Product::GetDisplayText(sep) + " (" + author + ")";
    }
};
```

# Description

+   - The Book class inherits the Product class. It adds a property named Author and overrides the GetDisplayText method.