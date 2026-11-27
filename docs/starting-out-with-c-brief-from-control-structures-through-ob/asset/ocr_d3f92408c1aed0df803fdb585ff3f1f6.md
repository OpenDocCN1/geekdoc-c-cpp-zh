```
int main()
{
    double cost; // To hold the item cost
    // Get the cost of the item.
    cout << "Enter the cost of the item: ";
    cin >> cost;
    // Create a Sale object for this transaction.
    // Specify the item cost, but use the default
    // tax rate of 5 percent.
    Sale itemSale(cost);
    // Set numeric output formatting.
    cout << fixed << showpoint << setprecision(2);
    // Display the sales tax and total.
    cout << "The amount of sales tax is $"
         << itemSale.getTax() << endl;
    cout << "The total of the sale is $"
         << itemSale.getTotal() << endl;
    return 0;
}
```

```
Program Output with Example Input Shown in Bold
Enter the cost of the item: 10.00 [Enter]
The amount of sales tax is $0.50
The total of the sale is $10.50
```

# More About the Default Constructor

It was mentioned earlier that when a constructor doesn't accept arguments, it is known as the default constructor. If a constructor has default arguments for all its parameters, it can be called with no explicit arguments. It then becomes the default constructor. For example, suppose the constructor for the Sale class had been written as the following:

```
Sale(double cost = 0.0, double rate = 0.05)
{
    itemCost = cost;
    taxRate = rate;
}
```

This constructor has default arguments for each of its parameters. As a result, the constructor can be called with no arguments, as shown here:

```
Sale itemSale;
```

This statement defines a Sale object. No arguments were passed to the constructor, so the default arguments for both parameters are used. Because this constructor can be called with no arguments, it is the default constructor.