```
// Perform the same two steps for subsequent items.
Item.lParam = 2;
spResultData->InsertItem(&Item);
Item.lParam = 3;
spResultData->InsertItem(&Item);
Item.lParam = 4;
spResultData->InsertItem(&Item);
Item.lParam = 5;
spResultData->InsertItem(&Item);
Item.lParam = 6;
spResultData->InsertItem(&Item);
Item.lParam = 7;
spResultData->InsertItem(&Item);

hr = S_OK;
break;
}
case MMCN_EXPAND :
```

Responding to MMC's request to show the component's data is straightforward. The code begins by adding two headers to the MMC display. It doesn't matter what view MMC is currently using; you'll definitely want the headers available if the user decides to use the Detail view, rather than one of the other views like Large Icon. In fact, the Detail view is the only useful view for this component, since the other views hide the data and we haven't implemented a dialog that could be used to display the data instead.

Once the two column headings are displayed, the next step is to initialize the RESULTDATAITEM data structure variable, Item. Notice that this is accomplished in three steps. First, the RESULTDATAITEM sets aside the memory required for the data structure. Second, the call to the memset() function zeroes the memory. Then, the code fills the data structure elements in. A special data structure element named mask contains constants that indicate which of the other data structure elements contain information. In this case, we'll use the str, nImage, and lParam data members to hold information. You'll also initialize nCol to 0 to ensure the component starts displaying information at the right column.

Notice that the str input value is MMC_CALLBACK. The Microsoft documentation seems to say you could place a string in this data member if the output consists of a single column of data, rather than rely on a callback function. However, it's safer and more flexible to rely on a callback function. You must use a callback function when displaying more than one column of data.

Adding the data to the MMC display comes next. You'll use the InsertItem() method to add new data items to the display. This method requires a single argument as input and a pointer to the item that you want to add, which must be a RESULTDATAITEM data structure. There are also methods for removing and modifying existing items should you wish to do so.

The rest of the code performs two tasks. First, it places a new value in lParam to indicate which kind of data to display. Second, it uses InsertItem() to add the item to the display.