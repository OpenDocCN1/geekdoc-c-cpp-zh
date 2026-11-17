The add_item function receives a price as an argument, and it must record the price. If the CashRegister object stores an array of entered prices, then the add_item function appends the price. On the other hand, if we decide to store just the item total and count, then the add_item function updates these two variables.

Finally, the Clear function must prepare the cash register for the next sale, either by emptying the array of prices or by setting the total and count to zero.

> Every object has its own set of data members.

We have now discovered two different ways of representing the data that the object needs. Either of them will work, and we have to make a choice. We will choose the simpler one: variables for the total price and the item count. (Other options are explored in Exercises P9.3 and P9.4.)

The data members are defined in the private section of the class definition:

```
class CashRegister
{
public:
    // See Section 9.2
private:
    int item_count;
    double total_price;
};
```

Every CashRegister object has a separate copy of these data members (see Figure 2).

Because the data members are defined to be private, only the member functions of the class can access them. Programmers using the CashRegister class cannot access the data members directly:

```
int main()
{
    ...
    cout << register1.item_count; // Error--use get_count() instead
    ...
}
```

> Private data members can only be accessed by member functions of the same class.

All data access must occur through the public interface. Thus, the data members of an object are effectively hidden from the programmer using the class. While it is theoretically possible in C++ to leave data members unencapsulated (by placing them into the public section), this is very uncommon in practice. We will always make all data members private in this book.

![](bbox=[0.38, 0.67, 0.88, 0.93])

**Figure 2** Data Members of CashRegister Objects