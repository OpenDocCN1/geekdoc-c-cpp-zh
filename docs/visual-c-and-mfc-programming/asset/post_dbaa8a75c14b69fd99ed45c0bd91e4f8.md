
```
TVS_HASLINES | TVS_HASBUTTONS | TVS_LINESATROOT |
TVS_SINGLEEXPAND | TVS_SHOWSELALWAYS |
TVS_TRACKSELECT;
CRect(10, 20, 100, 0x1221);
TreeSoft->InsertItem("Office Production");
return TRUE; // return TRUE unless you set the focus to a control
}
```

In this case, the item would appear as the root. You can add as many nodes like that and each would appear as a root.

```
BOOL CControlsDlg::OnInitDialog()
{
	CDialog::OnInitDialog();
	SetIcon(m_hIcon, TRUE); // Set big icon
	SetIcon(m_hIcon, FALSE); // Set small icon
	// TODO: Add extra initialization here
	TreeSoft->Create(WS_CHILD | WS_VISIBLE | WS_BORDER | WS_TABSTOP |
	TVS_HASLINES | TVS_HASBUTTONS | TVS_LINESATROOT |
	TVS_SINGLEEXPAND | TVS_SHOWSELALWAYS |
	TVS_TRACKSELECT,
	CRect(10, 10, 200, 100), this, 0x1221);
	TreeSoft->InsertItem("Office Production");// TVI_ROOT);
	TreeSoft->InsertItem("Company Management");
	TreeSoft->InsertItem("Software Development");
	TreeSoft->InsertItem("Human Interaction");
	return TRUE; // return TRUE unless you set the focus to a control
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_669_0.png)

### Figure 60: A Tree List With All Items As Roots

When calling this version of the InsertItem() method, if you do not pass the second argument, the node is created as root. This is because the root item has an HTREEITEM value of TVI_ROOT, which is passed as default. You can also pass the second argument as NULL, which would produce the same effect.

The InsertItem() method returns an HTREEITEM value. You can use this value as a parent to a leaf item. This is done by passing it as the second argument when creating a leaf. Here is an example:

```
BOOL CControlsDlg::OnInitDialog()
{
	CDialog::OnInitDialog();
	SetIcon(m_hIcon, TRUE); // Set big icon
	SetIcon(m_hIcon, FALSE); // Set small icon

	// TODO: Add extra initialization here
	TreeSoft->Create(WS_CHILD | WS_VISIBLE | WS_BORDER | WS_TABSTOP |
	TVS_HASLINES | TVS_HASBUTTONS | TVS_LINESATROOT |
	TVS_SINGLEEXPAND | TVS_SHOWSELALWAYS |
	TVS_TRACKSELECT,
	CRect(10, 10, 200, 200), this, 0x1221);

	HTREEITEM hTree, hCompany;

	hTree = TreeSoft->InsertItem("Software Production", TVI_ROOT);
	hCompany = TreeSoft->InsertItem("Microsoft", hTree);
	TreeSoft->InsertItem("Office", hCompany);
	TreeSoft->InsertItem("Visual Studio", hCompany);
	TreeSoft->InsertItem("Servers", hCompany);
	hCompany = TreeSoft->InsertItem("Jasc", hTree);
	TreeSoft->InsertItem("Paint Shop Pro", hCompany);
	TreeSoft->InsertItem("Animation Shop", hCompany);
	hCompany = TreeSoft->InsertItem("Lotus", hTree);
	TreeSoft->InsertItem("Notes", hCompany);
	TreeSoft->InsertItem("Smart Office", hCompany);
	hCompany = TreeSoft->InsertItem("Macromedia", hTree);
	TreeSoft->InsertItem("Flash", hCompany);

	return TRUE; // return TRUE unless you set the focus to a control
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_670_0.png)

When using the **InsertItem()** method as we have done so far, the items are added in the order of their appearance. Besides creating new nodes, the **InsertItem()** methods also allows you to control the order in which to insert the new item. The new leaf can be added as the first or the last child of a node. To do this, pass a third argument to this version of the **InsertItem()** method and give it the **TVI_FIRST** to be the first child or **TVI_LAST** to be the last child of the current parent node. Consider the following example:

```
BOOL CControlsDlg::OnInitDialog()
{
	CDialog::OnInitDialog();

	SetIcon(m_hIcon, TRUE); // Set big icon
	SetIcon(m_hIcon, FALSE); // Set small icon

	// TODO: Add extra initialization here
	TreeSoft->Create(WS_CHILD | WS_VISIBLE | WS_BORDER | WS_TABSTOP |
                 TVS_HASLINES | TVS_HASBUTTONS | TVS_LINESATROOT |
                 TVS_SINGLEEXPAND | TVS_SHOWSELALWAYS |
                 TVS_TRACKSELECT,
                 CRect(10, 10, 220, 200), this, 0x1221);

	HTREEITEM hTree, hCompany;

	hTree = TreeSoft->InsertItem("Software Production", TVI_ROOT);
	hCompany = TreeSoft->InsertItem("Microsoft", hTree);
	TreeSoft->InsertItem("Office", hCompany);
	TreeSoft->InsertItem("Graphics Manipulation", hCompany, TVI_LAST);
	TreeSoft->InsertItem("Project Management", hCompany);
	TreeSoft->InsertItem("Software Development", hCompany);
	TreeSoft->InsertItem("Operating Systems", hCompany, TVI_FIRST);
	TreeSoft->InsertItem("Software Documentation", hCompany);

	hCompany = TreeSoft->InsertItem("Jasc", hTree);
	TreeSoft->InsertItem("Paint Shop Pro", hCompany);
	TreeSoft->InsertItem("Animation Shop", hCompany);
	hCompany = TreeSoft->InsertItem("Lotus", hTree);
	TreeSoft->InsertItem("Notes", hCompany);
	hCompany = TreeSoft->InsertItem("Smart Office", hCompany);
	hCompany = TreeSoft->InsertItem("Macromedia", hTree);
	TreeSoft->InsertItem("Flash", hCompany);

	return TRUE; // return TRUE unless you set the focus to a control
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_671_0.png)

## Practical Learning: Configuring a Tree Control

- 1. To create the items for the tree control, access the OnInitDialog() event of the CCArInventory2Dlg class and type the following:

```
BOOL CCArInventory2Dlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // Set the icon for this dialog. The framework does this automatically
    // when the application's main window is not a dialog
    SetIcon(m_hIcon, TRUE); // Set big icon
    SetIcon(m_hIcon, FALSE); // Set small icon

    // TODO: Add extra initialization here
    HTREEITEM hItem, hCar;

    hItem = m_CarTree.InsertItem("Car Listing", TVI_ROOT);

    hCar = m_CarTree.InsertItem("Economy", hItem);
    m_CarTree.InsertItem("BH-733", hCar);
    m_CarTree.InsertItem("SD-397", hCar);
    m_CarTree.InsertItem("JU-538", hCar);
    m_CarTree.InsertItem("D-285", hCar);
    m_CarTree.InsertItem("AK-830", hCar);

    hCar = m_CarTree.InsertItem("Compact", hItem);
    m_CarTree.InsertItem("HG-490", hCar);
    m_CarTree.InsertItem("PE-473", hCar);
    hCar = m_CarTree.InsertItem("Standard", hItem);
    m_CarTree.InsertItem("SO-398", hCar);
    m_CarTree.InsertItem("DF-438", hCar);
    m_CarTree.InsertItem("TS-833", hCar);

    hCar = m_CarTree.InsertItem("Full Size", hItem);
    m_CarTree.InsertItem("PD-304", hCar);

    hCar = m_CarTree.InsertItem("Mini Van", hItem);
    m_CarTree.InsertItem("ID-497", hCar);
    m_CarTree.InsertItem("RU-304", hCar);
    m_CarTree.InsertItem("DK-905", hCar);

    hCar = m_CarTree.InsertItem("SUV", hItem);
    m_CarTree.InsertItem("FF-948", hCar);
    m_CarTree.InsertItem("AD-940", hCar);

    hCar = m_CarTree.InsertItem("Truck", hItem);
    m_CarTree.InsertItem("HD-394", hCar);

    return TRUE; // return TRUE unless you set the focus to a control
}
```

- 2. Execute the program to test the tree control

![](img/8d750926e7c1e0d6ded8725292a4384d_672_0.png)

- 3. Close it and return to MSVC

- 4. Import the cars from the Cars folder that accompany this book and change their IDs accordingly to their file name. An example would be IDB_CIVIC for the civic.mdb

- 5. Design the rest of the dialog box with additional controls as follows:

![](img/8d750926e7c1e0d6ded8725292a4384d_673_0.png)

| Control | ID | Caption | Other Properties |
| :--- | :--- | :--- | :--- |
| Picture | | | 238 x 216 |
| Static Text | | Make: | |
| Edit Text | IDC_MAKE | | |
| Static Text | | Model: | |
| Edit Text | IDC_MODEL | | |
| Static Text | | Year: | |
| Edit Box | IDC_YEAR | | Align Text: Right Number: True |
| Static Text | | Doors: | |
| Edit Box | IDC_DOORS | | Align Text: Right Number: True |
| Static Text | | Mileage: | |
| Edit Box | IDC_MILEAGE | | Align Text: Right Number: True |
| Static Text | | Transmission: | |
| Combo Box | IDC_TRANSMISSION | | Type: Drop List Data: Automatic;Manual |
| Group Box | | Options | |
| Check Box | IDC_AC | Air Condition | Left Text: True |
| Check Box | IDC_AIR_BAGS | Air Bags | Left Text: True |
| Check Box | IDC_CRUISE_CONTROL | Cruise Control | Left Text: True |
| Check Box | IDC_CONVERTIBLE | Convertible | Left Text: True |
| Check Box | IDC_CASSETTE | Cassette | Left Text: True |
| Check Box | IDC_CD_PLAYER | CD Player | Left Text: True |
| Picture | IDC_PICTURE | | Type: Bitmap Image: IDB_ESCORT Center Image: True Dimensions: 210x 86 |

- 6. Add a variable to each non-static control as follows:

| ID | Type | Name | Type | Name |
| :--- | :--- | :--- | :--- | :--- |
| IDC_MAKE | CString | m_Make | | |
| IDC_MODEL | CString | m_Model | | |
