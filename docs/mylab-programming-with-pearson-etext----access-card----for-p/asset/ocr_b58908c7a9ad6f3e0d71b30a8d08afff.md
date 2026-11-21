# DISPLAY 5.9 Supermarket Pricing (part 2 of 2)

```
{
    using namespace std;
    cout<< "This program determines the retail price for\n"
    << "an item at a Quick-Shop supermarket store.\n";
}
//Uses iostream:
void get_input(double& cost, int& turnover)
{
    using namespace std;
    cout << "Enter the wholesale cost of item: $";
    cin >> cost;
    cout << "Enter the expected number of days until sold: ";
    cin >> turnover;
}
//Uses iostream:
void give_output(double cost, int turnover, double price)
{
    using namespace std;
    cout.setf(ios::fixed);
    cout.setf(ios::showpoint);
    cout.precision(2);
    cout << "Wholesale cost = $" << cost << endl
    << "Expected time until sold = "
    << turnover << " days" << endl
    << "Retail price = $" << price << endl;
}
//Uses defined constants LOW_MARKUP, HIGH_MARKUP, and THRESHOLD:
double price(double cost, int turnover)
{
    if (turnover < THRESHOLD)
    return ( cost + (LOW_MARKUP * cost) );
    else
    return ( cost + (HIGH_MARKUP * cost) );
}
```

# Sample Dialogue

This program determines the retail price for an item at a Quick-Shop supermarket store. Enter the wholesale cost of item: $1.21 Enter the expected number of days until sold: 5 Wholesale cost = $1.21 Expected time until sold = 5 days Retail price = $1.27