# The code for the ProductList class

```
public ref class ProductList
{
    private: List<Product^>^ products;

    public: delegate void ChangeHandler(ProductList^ products);
    public: event ChangeHandler^ Changed;

    public: ProductList()
    {
        products = gcnew List<Product^>();
    }

    public: property int Count
    {
        int get()
        {
            return products->Count;
        }
    }

    public: property Product^ default[int]
    {
        Product^ get(int i)
        {
            if (i < 0)
            {
                throw gcnew ArgumentOutOfRangeException(i.ToString());
            }
            else if (i >= products->Count)
            {
                throw gcnew ArgumentOutOfRangeException(i.ToString());
            }
            return products[i];
        }
        void set(int i, Product^ value)
        {
            products[i] = value;
            Changed(this);
        }
    }

    public: property Product^ default[String^]
    {
        Product^ get(String^ code)
        {
            for each (Product^ p in products)
            {
                if (p->Code == code)
                return p;
            }
            return nullptr;
        }
    }
}
```