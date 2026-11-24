# # 9.6 Implementing Methods

When implementing a class, you need to provide the bodies for all methods. Implementing a method is very similar to implementing a function, with one essential difference: You access the instance variables of the object in the method body.

For example, here is the implementation of the `addItem` method of the `CashRegister` class. (You can find the remaining methods at the end of this section.)

```
def addItem(self, price):
    self.__itemCount = self.__itemCount + 1
    self.__totalPrice = self.__totalPrice + price
```

As with the constructor, every method must include the special `self` parameter variable, and it must be listed first. When a method is called,

> The object on which a method is applied is automatically passed to the self parameter variable of the method.

`register1.addItem(2.95)` a reference to the object on which the method was invoked (`register1`) is automatically passed to the `self` parameter variable (see Figure 4). The remaining parameter variables must be supplied as arguments of the method call. In the preceding example, the `price` parameter variable is set to 2.95.

![](bbox=[0.36, 0.445, 0.835, 0.9])

**Figure 4** Assignment of the self Reference