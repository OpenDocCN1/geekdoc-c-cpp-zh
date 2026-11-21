```
int main()
{
   Sale simple(10.00); //One item at $10.00.
   DiscountSale discount(11.00, 10);//One item at $11.00 at 10% discount.

   cout.setf(ios::fixed);
   cout.setf(ios::showpoint);
   cout.precision(2);

   if (discount < simple)
   {
      cout << "Discounted item is cheaper.\n";
      cout << "Savings is $" << simple.savings(discount) << endl;
   }
   else
      cout << "Discounted item is not cheaper.\n";

   return 0;
}
```

# Sample Dialogue

> Discounted item is cheaper.
> Savings is $0.10

There are a number of technical details you need to know in order to use virtual functions in C++. We list them here:

+   - If a function will have a different definition in a derived class than in the base class and you want it to be a virtual function, you add the keyword virtual to the function declaration in the base class. You do not need to add the reserved word virtual to the function declaration in the derived class. If a function is virtual in the base class, then it is automatically virtual in the derived class. (However, it is a good idea to label the function declaration in the derived class virtual, even though it is not required.)
+   - The reserved word virtual is added to the function declaration and not to the function definition.
+   - You do not get a virtual function and the benefits of virtual functions unless you use the keyword virtual.

Since virtual functions are so great, why not make all member functions virtual? Almost the only reason for not always using virtual functions is