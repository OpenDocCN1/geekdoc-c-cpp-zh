then return, the exchange rate (you probably wouldn't need a setter in this case). If you do that, though, be sure to implement the accessor in a way that is consistent with the property's attributes. Creating your own accessors for properties is another topic that is beyond the scope of this book.

+   The accessor does not have to be named the same as the instance variable. If you want to hide the name of the instance variable, you can use

```
@property (readwrite, getter=myExchangeRate)
double exchangeRate;
```