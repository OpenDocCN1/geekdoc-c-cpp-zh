```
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
```

+   4. Test the application

![](bbox=[0.295, 0.455, 0.795, 0.645])

+   5. Close it and return to MSVC

+   6. To prepare the view for display transition, in the header file of the view, declare two member functions as follows:
+   public:
+   DWORD GetViewType(void);
+   BOOL SetViewType(DWORD dwViewType);
+   };

+   7. In the source file of the view, implement the member functions as follows:
+   DWORD CCountriesView::GetViewType(void)
+   {
+       return (GetStyle() & LVS_TYPEMASK);
+   }
+   
+   BOOL CCountriesView::SetViewType(DWORD dwViewType)
+   {