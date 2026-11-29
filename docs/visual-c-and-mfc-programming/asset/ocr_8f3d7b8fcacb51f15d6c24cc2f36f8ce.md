```
// Disable the Three radio button
rdoThree->EnableWindow(TRUE);

ProcessOrder();
}
```

+   12. Call the above member function in EACH event. Here is one example (to save printing paper):

```
void CIceCreamOrderDlg::OnBnClickedFlavors()
{
    // TODO: Add your control notification handler code here
    ProcessOrder();
}
```

+   13. Test the application

![](bbox=[0.29, 0.295, 0.87, 0.63])

+   14. Return to MSVC

# 19.2 Check Boxes

# 19.2.1 Introduction

A check box is a Windows control that allows the user to set or change the value of an item as true or false. The control appears as a small square \(\varnothing\). When this empty square is clicked, it gets marked by a check symbol \(\checkmark\). These two states control the check box as checked \(\checkmark\) or unchecked \(\varnothing\).

Like the radio button, the check box does not indicate what it is used for. Therefore, it is usually accompanied by a label that displays an explicit and useful string. The label can