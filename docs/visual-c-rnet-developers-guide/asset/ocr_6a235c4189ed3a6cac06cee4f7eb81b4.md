# Note

Because of the way that Visual C++ mangles the ID of ID_EDIT_FIND, you'll probably need to change the message map entry near the beginning of the OLEDBView::CPP file to read ON_COMMAND(ID_EDIT_FIND, COLEDBView::OnEditFind). Make sure you declare the method, if necessary.

Type OnEditFind in the COMMAND field, then press ENTER. It's time to add the code required to search the database. Listing 8-2 shows the code we'll use in this case.

# Listing 8-2

```
// Added for Find Food ID dialog support.
#include "FindFoodID.h"

void COLEDBView::OnEditFind()
{
    CFindFoodID    oFindIt;    // An instance of our dialog
    box.
    BOOL    lFound = false;    // Did we find a match
    record?
    BOOL    EndOfRowset = false; // End of the rowset?
    HRESULT    hr = S_OK;    // Operation Result
    ColeCurrency ProdPrice;    // Price of product.
    ColeDateTime ProdDate;    // Date of purchase.
    CString    cNumeric;    // Text form of numeric data.

    // Display the dialog and determine which button the user pressed
    // to exit.
    if (oFindIt.DoModal() == IDOK)
    {
    // Go to the beginning of the query and search
    // for the Food ID entered by the user.
    m_pSet->MoveFirst();

    // Continue searching until we come to the end of the database
    // or we find a matching value.
    while (!EndOfRowset ^ lFound)
    {
    // Check if the value is equal.
    if (oFindIt.m_FindFoodID == CString(m_pSet->
    >m_FoodsFoodID())
    lFound = TRUE;
```