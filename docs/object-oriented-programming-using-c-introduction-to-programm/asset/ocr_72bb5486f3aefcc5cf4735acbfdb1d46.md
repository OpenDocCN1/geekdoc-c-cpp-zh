# »TWO TRUTHS AND A LIE: OVERRIDING AND OVERLOADING PARENT CLASS FUNCTIONS

+   1. Any child class function with the same name and argument list as the parent overrides the parent function.
+   2. Any child class function with the same name as the parent, yet with an argument list that differs from the parent's, overrides the parent function.
+   3. A child class object can use its own functions or its parent's protected functions, but a parent object cannot use its child functions' protected functions.

The false statement is #2. Any child class function with the same name as its parent overrides the parent's function from the parent object.

# PROVIDING FOR BASE CLASS CONSTRUCTION

When you instantiate an object in a C++ program, you automatically call its constructor function. This pattern holds true whether you write a custom constructor or use a default constructor. When you instantiate a class object that has been derived from another class, a constructor for the base class is called first, followed by the derived class constructor. This format is followed even if the base and derived classes both have only default constructors. If a base class does not contain a default constructor—that is, if the base class contains only constructors that require arguments—then you must provide a constructor for every derived class, even if the derived class does not need a constructor for any other reason.

For example, consider a class developed for all items sold by a pet store. As shown in Figure 10-20, the PetStoreItem class might contain data members for stock number and price. The constructor accepts values for the arguments and assigns them.

```
class PetStoreItem
{
   protected:
      int stockNum;
      double price;
   public:
      PetStoreItem(int, double);
};
PetStoreItem::PetStoreItem(int stock, double pr)
{
   stockNum = stock;
   price = pr;
}
```

Figure 10-20 The PetStoreItem class