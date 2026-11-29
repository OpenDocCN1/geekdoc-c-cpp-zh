+   20. Test the application and return to MSVC
+   21. Display the Add Resource dialog box and double-click Bitmap
+   22. On the Properties window, change the ID of the bitmap to IDB_LARGE and change its dimensions 320x32
+   23. Design the bitmap as follows or import the Large.bmp file from the resources that accompany this book:

![](bbox=[0.14, 0.225, 0.86, 0.315])

![](bbox=[0.14, 0.32, 0.86, 0.415])

+   24. Add another bitmap. Change its ID to IDB_SMALL and change its dimensions 160x32
+   25. Design the bitmap as follows or import the small.bmp bitmap it from the resources that accompany this book:

![](bbox=[0.23, 0.52, 0.85, 0.62])

![](bbox=[0.23, 0.63, 0.85, 0.75])

+   26. In the header file of the view class, declare two CImageList variables named m_Large and m_Small

```
protected:
CImageList m_Large;
CImageList m_Small;
```

```
// Generated message map functions
```

```
protected:
```