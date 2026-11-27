```
return 0;
}
/*------------------------------------------------------------*
 * This function stores data input by the user in the members of an *
 * inventory structure variable passed to the function by reference. *
 *------------------------------------------------------------*/
void getstdata(struct inventory item)
{
   cout << "Enter the part number: ";
   cin >> item.partnum;
   cout << "Enter a brief description: ";
   cin.get(item.descrip, 31);
   cin.get();
   cout << "Enter the number of parts on hand: ";
   cin >> item.onhand;
   cout << "Enter the unit price: ";
   cin >> item.price;
}
```

```
/*------------------------------------------------------------*
 * This function displays the data stored in the members of *
 * an inventory structure variable passed to it as an argument. *
 *------------------------------------------------------------*/
void showstdata(struct inventory item)
{
   cout << fixed << showpoint << setprecision(2) << endl;
   cout << "Description: " << item.descrip << endl;
   cout << "Part Number: " << item.partnum << endl;
   cout << "Units on Hand: " << item.onhand << endl;
   cout << "Price: $" << item.price << endl;
}
```

```
Program Output with Example Input Shown in Bold
Enter the part number: [500][Enter]
Enter a brief description: [Valve cover gasket][Enter]
Enter the number of parts on hand: [15][Enter]
Enter the unit price: [12.95][Enter]

Description: Valve cover gasket
Part Number: 500
Units on Hand: 15
Price: $12.95
```