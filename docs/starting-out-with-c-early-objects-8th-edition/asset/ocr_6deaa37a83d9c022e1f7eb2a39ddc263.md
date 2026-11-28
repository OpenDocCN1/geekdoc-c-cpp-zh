# Program 4-30 (continued)

```
if ((planted == 'Y') || (planted == 'y'))
    plantingCost = totalTreeCost / 2;
else if((delivered == 'Y') || (delivered == 'y'))
    if (numTrees <= 5)
        deliveryCost = PER_TREE_DELIVERY * numTrees;
    else
        deliveryCost = MAX_DELIVERY;
//else planting and delivery costs both remain 0.0
totalCharges = totalTreeCost + deliveryCost + plantingCost;
// Display information on the invoice
cout << fixed << showpoint << setprecision(2);
cout << "\n\n Green Fields Landscaping\n"
     << " Evergreen Tree Purchase\n\n";
cout << setw(2) << numTrees << " trees @ $" << setw(6) << treeCost
     << " each = $" << setw(8) << totalTreeCost << endl;
cout << "Delivery charge $" << setw(8) << deliveryCost << endl;
cout << "Planting charge $" << setw(8) << plantingCost << endl;
cout << " " << endl;
cout << "Total Amount Due $" << setw(8) << totalCharges << endl << endl;
return 0;
}
```

# Program Output with Example Input Shown in Bold

```
Green Fields Landscaping
Evergreen Tree Purchase

Number of trees purchased: 4[Enter]
Tree height to the nearest foot: 7[Enter]
Will Green Fields do the planting?(Y/N): y[Enter]

Green Fields Landscaping
Evergreen Tree Purchase

4 trees @ $ 99.00 each =       $ 396.00
Delivery charge               $ 0.00
Planting charge               $ 198.00
Total Amount Due              $ 594.00
```