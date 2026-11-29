
iCtrl.SetItemText(nItem, 1, "17.075.200"); iCtrl.SetItemText(nItem, 2, "144.526.279");
iCtrl.SetItemText(nItem, 3, "Moscow"); iCtrl.SetItemText(nItem, 4, "24 August 1991");
iCtrl.SetItemText(nItem, 5, "ru");

nItem = iCtrl.InsertItem(0, "Armenia");
iCtrl.SetItemText(nItem, 1, "29.800.00"); iCtrl.SetItemText(nItem, 2, "3.326.448");
iCtrl.SetItemText(nItem, 3, "Yerevan"); iCtrl.SetItemText(nItem, 4, "21 September 1991");
iCtrl.SetItemText(nItem, 5, "am");

nItem = iCtrl.InsertItem(0, "Iran");
iCtrl.SetItemText(nItem, 1, "1 648 000"); iCtrl.SetItemText(nItem, 2, "68.278.826");
iCtrl.SetItemText(nItem, 3, "Tehran"); iCtrl.SetItemText(nItem, 4, "1 April 1979");
iCtrl.SetItemText(nItem, 5, "ir");

nItem = iCtrl.InsertItem(0, "Colombia");
iCtrl.SetItemText(nItem, 1, "1 138.910"); iCtrl.SetItemText(nItem, 2, "41.662.073");
iCtrl.SetItemText(nItem, 3, "Bogota"); iCtrl.SetItemText(nItem, 4, "20 July 1810");
iCtrl.SetItemText(nItem, 5, "co");

nItem = iCtrl.InsertItem(0, "Angola");
iCtrl.SetItemText(nItem, 1, "1 246.700"); iCtrl.SetItemText(nItem, 2, "10.766.471");
iCtrl.SetItemText(nItem, 3, "Luanda"); iCtrl.SetItemText(nItem, 4, "11 November 1975");
iCtrl.SetItemText(nItem, 5, "ao");
}

- 4. Test the application

![](img/8d750926e7c1e0d6ded8725292a4384d_699_0.png)

- 5. Close it and return to MSVC
- 6. To prepare the view for display transition, in the header file of the view, declare two member functions as follows:
  - public:
  - DWORD GetViewType(void);
  - BOOL SetViewType(DWORD dwViewType);
  - };
- 7. In the source file of the view, implement the member functions as follows:
  - DWORD CCountriesView::GetViewType(void)
  - {
  -     return (GetStyle() & LVS_TYPEMASK);
  - }
  -    
  - BOOL CCountriesView::SetViewType(DWORD dwViewType)
  - {
  - }
  - return (ModifyStyle(LVS_TYPEMASK, dwViewType & LVS_TYPEMASK));

- 8. From the Resource View tab, display the IDR_MAINFRAME menu. In the View category, add a separator in the first empty item
- 9. Click the next empty field and, in the Properties window, click the ID field. Then click its arrow to select ID_VIEW_LARGEICON. Set its Caption to Large &Icons
- 10. In the same way, set the ID of the next item to ID_VIEW_SMALLICON and set its Caption to &Small Icons
- 11. In the same way, set the ID of the next item to ID_VIEW_LIST and set its Caption to &List
- 12. In the same way, set the ID of the next item to ID_VIEW_DETAILS and set its Caption to &Details
- 13. To allow the user to change views, right-click the Large Icons menu item and click Add Event Handler...
- 14. In the Message Type list, accept the COMMAND message. In the Class List, click the view class. In the Function Handler Name, change the name to OnViewLargeIcon
- 15. Click Add And Edit and implement the message as follows:
  ```
  void CCountriesView::OnViewLargeIcon()
  {
      // TODO: Add your command handler code here
      if (GetViewType() == LVS_ICON )
          SetViewType(LVS_ICON);
  }
  ```
- 16. In the same way, Add An Event Handler for the Small Icons menu item. Associate its COMMAND message with the view class. Change its name to OnViewSmallIcon
- 17. Implement it as follows:
  ```
  void CCountriesView::OnViewSmallIcon()
  {
      // TODO: Add your command handler code here
      if (GetViewType() == LVS_SMALLICON )
          SetViewType(LVS_SMALLICON);
  }
  ```
- 18. In the same way, Add An Event Handler for the List menu item. Associate its COMMAND message with the view class and implement it as follows:
  ```
  void CCountriesView::OnViewList()
  {
      // TODO: Add your command handler code here
      if (GetViewType() == LVS_LIST )
          SetViewType(LVS_LIST);
  }
  ```
- 19. In the same way, Add An Event Handler for the List menu item. Associate its COMMAND message with the view class and implement it as follows:
  ```
  void CCountriesView::OnViewDetails()
  {
      // TODO: Add your command handler code here
      if (GetViewType() == LVS_REPORT )
          SetViewType(LVS_REPORT);
  }
  ```

- 20. Test the application and return to MSVC
- 21. Display the Add Resource dialog box and double-click Bitmap
- 22. On the Properties window, change the ID of the bitmap to IDB_LARGE and change its dimensions 320x32
- 23. Design the bitmap as follows or import the Large.bmp file from the resources that accompany this book:

![](img/8d750926e7c1e0d6ded8725292a4384d_701_0.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_701_1.png)

- 24. Add another bitmap. Change its ID to IDB_SMALL and change its dimensions 160x32
- 25. Design the bitmap as follows or import the small.bmp bitmap it from the resources that accompany this book:

![](img/8d750926e7c1e0d6ded8725292a4384d_701_2.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_701_3.png)

- 26. In the header file of the view class, declare two CImageList variables named m_Large and m_Small
  ```
  protected:
  CImageList m_Large;
  CImageList m_Small;
  ```

  // Generated message map functions

  ```
  protected:
  ```

  ```
  };
  DECLARE_MESSAGE_MAP()
  ```

- 27. To use the new bitmaps, change the OnInitialUpdate() event of the view class as follows:
  ```
  void CCountriesView::OnInitialUpdate()
  {
  	CListView::OnInitialUpdate();

  	// TODO: You may populate your ListView with items by directly accessing
  	// its list control through a call to GetListCtrl().
  	CListCtrl& Ctrl = GetListCtrl();

  	ICtrl.InsertColumn(0, "Name", LVCFMT_LEFT, 100);
  	ICtrl.InsertColumn(1, "Area km2", LVCFMT_RIGHT, 80);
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
  	ICtrl.SetItemText(nItem, 3, "Moscow");   ICtrl.SetItemText(nItem, 4, "24 August 1991");
  	ICtrl.SetItemText(nItem, 5, "ru");

  	nItem = ICtrl.InsertItem(0, "Armenia", 1);
  	ICtrl.SetItemText(nItem, 1, "29,800");   ICtrl.SetItemText(nItem, 2, "3.326 448");
  	ICtrl.SetItemText(nItem, 3, "Yerevan");   ICtrl.SetItemText(nItem, 4, "21 September 1991");
  	ICtrl.SetItemText(nItem, 5, "am");

  	nItem = ICtrl.InsertItem(0, "Iran", 3);
  	ICtrl.SetItemText(nItem, 1, "1 648 000");   ICtrl.SetItemText(nItem, 2, "68,278,826");
  	ICtrl.SetItemText(nItem, 3, "Tehran");   ICtrl.SetItemText(nItem, 4, "1 April 1979");
  	ICtrl.SetItemText(nItem, 5, "ir");

  	nItem = ICtrl.InsertItem(0, "Colombia", 2);
  	ICtrl.SetItemText(nItem, 1, "1,138,910");   ICtrl.SetItemText(nItem, 2, "41,662,073");
  	ICtrl.SetItemText(nItem, 3, "Bogota");   ICtrl.SetItemText(nItem, 4, "20 July 1810");
  	ICtrl.SetItemText(nItem, 5, "co");

  	nItem = ICtrl.InsertItem(0, "Angola", 0);
  	ICtrl.SetItemText(nItem, 1, "1,246,700");   ICtrl.SetItemText(nItem, 2, "10,766,471");
  	ICtrl.SetItemText(nItem, 3, "Luanda");   ICtrl.SetItemText(nItem, 4, "11 November 1975");
  	ICtrl.SetItemText(nItem, 5, "ao");
  }
  ```

- 28. Test the application and return to MSVC
