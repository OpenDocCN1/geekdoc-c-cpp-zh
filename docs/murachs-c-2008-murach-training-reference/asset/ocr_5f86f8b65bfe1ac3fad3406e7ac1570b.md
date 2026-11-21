# The code for a simple ProductList class

```
public ref class ProductList
{
   private: List<Product^>^ products;

   public: ProductList(void)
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

   public: void Add(Product^ product)
   {
      products->Add(product);
   }

   public: void Add(String^ code, String^ description, double price)
   {
      Product^ p = gcnew Product(code, description, price);
      products->Add(p);
   }

   public: Product^ GetProductByIndex(int i)
   {
      return products[i];
   }

   public: void Remove(Product^ product)
   {
      products->Remove(product);
   }

   public: void Fill()
   {
      products = ProductDB::GetProducts();
   }

   public: void Save()
   {
      ProductDB::SaveProducts(products);
   }
};
```