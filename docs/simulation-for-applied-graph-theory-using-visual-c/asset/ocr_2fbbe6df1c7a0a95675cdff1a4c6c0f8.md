In the above message handler, ObjectId is the control id and EventHandler is the name of the function that will respond to this event. For example, a function called OnButton() below responds to a click of a button with id IDC_BUTTON:

```
ON_BN_CLICKED (IDC_BUTTON, OnButton)
```

# 2.6.4 List View Window

A list view window is a child window within the main window for displaying a large table of data within its limited rectangular display area. The window is an object created from the MFC class called CListCtrl. The window has automatic vertical and horizontal scrolling bars that allowed viewing beyond its physical space. A large matrix of size 50 x 50, for example, can be viewed in this window by scrolling vertically and horizontally through the bars. Figure 2.19 shows a typical list view window having 20 rows and 20 columns of data. The window has a horizontal bar for scrolling the columns (1–20) but no vertical bar because the size is enough for accommodating 20 rows of data.

In utilizing the resources in the list view window, a header file in MFC called afxcmn.h needs to be included. A list view box can have a flexible size and can be placed anywhere in the main window. More than one list view box can be created and displayed in the main window, which allows viewing of several different sets of data simultaneously.

Three steps are involved in creating a list view window. The first step is creating the window, the second step is creating the columns, and the third step is creating the rows for inserting the data. In designing a list view box, a list view object is first created from the CListCtrl class, as follows:

```
CListCtrl TableName;
```

![](bbox=[0.255, 0.57, 0.745, 0.89])

FIGURE 2.19 List view window showing a table of data.