# Program 4-30 (continued)

```
int main()
{
    const double PRICE_1 = 39.00,     // Set prices for different
                   PRICE_2 = 69.00,     // size trees
                   PRICE_3 = 99.00,
                   PRICE_4 = 199.00;

    const double PER_TREE_DELIVERY = 20.00, // Set delivery fees
                   MAX_DELIVERY = 100.00;

    int      numTrees,              // Number of evergreen trees purchased
           height;                 // Tree height to the nearest foot
    char   planted,                 // Are trees to be planted?('Y'/'N')
           delivered;              // Are trees to be delivered?('Y'/'N')
    double treeCost,                // Cost of a particular tree
           totalTreeCost,          // Total price for all the trees
           deliveryCost = 0.0,     // Delivery cost for all the trees
           plantingCost = 0.0,     // Planting cost for all the trees
           totalCharges;           // Total invoice amount

    // Display purchase screen and get purchase information
    cout << "      Green Fields Landscaping\n"
         << "      Evergreen Tree Purchase\n\n";
    cout << "Number of trees purchased: ";
    cin  >> numTrees;
    cout << "Tree height to the nearest foot: ";
    cin  >> height;
    cout << "Will Green Fields do the planting?(Y/N): ";
    cin  >> planted;

    if (! (planted == 'Y'  ||  planted == 'y'))
{   cout << "Do you want the trees delivered?  (Y/N): ";
        cin  >> delivered;
}

    // Calculate costs
    if (height < 3)
        treeCost = PRICE_1;
    else if(height <= 5)
        treeCost = PRICE_2;
    else if(height <= 8)
        treeCost = PRICE_3;
    else
        treeCost = PRICE_4;

    totalTreeCost = numTrees * treeCost;
```