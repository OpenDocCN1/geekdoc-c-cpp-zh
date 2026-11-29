```
};
DECLARE_MESSAGE_MAP()
```

+   27. To use the new bitmaps, change the OnInitialUpdate() event of the view class as follows:

```
void CCountriesView::OnInitialUpdate()
{
	CListView::OnInitialUpdate();

	// TODO: You may populate your ListView with items by directly accessing
	// its list control through a call to GetListCtrl().
	CListCtrl& Ctrl = GetListCtrl();

	ICtrl.InsertColumn(0, "Name", LVCFMT_LEFT, 100);
	ICtrl.InsertColumn(1, "Area km226", LVCFMT_RIGHT, 80);
	ICtrl.InsertColumn(2, "Population", LVCFMT_RIGHT, 100);
	ICtrl.InsertColumn(3, "Capital", LVCFMT_LEFT, 80);
	ICtrl.InsertColumn(4, "Independence", LVCFMT_RIGHT, 115);
	ICtrl.InsertColumn(5, "Code", LVCFMT_CENTER, 40);

	ICtrl.SetExtendedStyle(LVS_EX_GRIDLINES | LVS_EX_FULLROWSELECT);

	ModifyStyle(0, LVS_REPORT);

	m_Small.Create(IDB_SMALL, 16, 0, RGB(226, 174, 87));
	m_Large.Create(IDB_LARGE, 32, 0, RGB(192, 192, 192));

	ICtrl.SetImageList(&m_Small, LVSIL_SMALL);
	ICtrl.SetImageList(&m_Large, LVSIL_NORMAL);

	int nItem;

	nItem = ICtrl.InsertItem(0, "Libya", 8);
	ICtrl.SetItemText(nItem, 1, "1,759,540"); ICtrl.SetItemText(nItem, 2, "5,499,074");
	ICtrl.SetItemText(nItem, 3, "Tripoli"); ICtrl.SetItemText(nItem, 4, "24 December 1951");
	ICtrl.SetItemText(nItem, 5, "ly");

	nItem = ICtrl.InsertItem(0, "Senegal", 7);
	ICtrl.SetItemText(nItem, 1, "196,190"); ICtrl.SetItemText(nItem, 2, "10,580,307");
	ICtrl.SetItemText(nItem, 3, "Dakar"); ICtrl.SetItemText(nItem, 4, "4 April 1960");
	ICtrl.SetItemText(nItem, 5, "sn");

	nItem = ICtrl.InsertItem(0, "Cuba", 6);
	ICtrl.SetItemText(nItem, 1, "110,860"); ICtrl.SetItemText(nItem, 2, "11,263,429");
	ICtrl.SetItemText(nItem, 3, "Havana"); ICtrl.SetItemText(nItem, 4, "20 May 1902");
	ICtrl.SetItemText(nItem, 5, "cu");

	nItem = ICtrl.InsertItem(0, "Spain", 5);
	ICtrl.SetItemText(nItem, 1, "504,782"); ICtrl.SetItemText(nItem, 2, "40,217,413");
	ICtrl.SetItemText(nItem, 3, "Pilot"); ICtrl.SetItemText(nItem, 4, "");
	ICtrl.SetItemText(nItem, 5, "es");

	nItem = ICtrl.InsertItem(0, "Indonesia", 4);
	ICtrl.SetItemText(nItem, 1, "1,919,440"); ICtrl.SetItemText(nItem, 2, "234,893,453");
	ICtrl.SetItemText(nItem, 3, "Jakarta"); ICtrl.SetItemText(nItem, 4, "17 August 1945");
	ICtrl.SetItemText(nItem, 5, "id");

	nItem = ICtrl.InsertItem(0, "Russia", 9);
	ICtrl.SetItemText(nItem, 1, "17,075,200"); ICtrl.SetItemText(nItem, 2, "144,526,278");
```