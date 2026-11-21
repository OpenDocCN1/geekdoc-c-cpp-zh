# Attributes of the DataPager control

| Attribute | Description |
| :--- | :--- |
| PageSize | Specifies the number of items to be displayed on each page. The default is 10. |
| PagedControlID | The ID of the ListView control that the DataPager control provides paging for. Used only if the DataPager control is placed outside the ListView control. |

# Attributes of the NextPreviousPagerField control

| Attribute | Description |
| :--- | :--- |
| ButtonType | The type of buttons to be used. You can specify Button, Image, or Link. |
| ShowFirstPageButton | Determines whether the first page button is displayed. Default is False. |
| ShowPreviousPageButton | Determines whether the previous page button is displayed. Default is True. |
| ShowNextPageButton | Determines whether the next page button is displayed. Default is True. |
| ShowLastPageButton | Determines whether the last page button is displayed. Default is False. |

# Attributes of the NumericPagerField control

| Attribute | Description |
| :--- | :--- |
| ButtonCount | The maximum number of buttons to be displayed. |
| ButtonType | The type of buttons to be used. You can specify Button, Image, or Link. |

# Aspx code for a DataPager control that uses both types of pagers

```
<asp:DataPager ID="DataPager1" runat="server" PageSize="4">
    <Fields>
        <asp:NextPreviousPagerField ButtonType="Button"
            ShowFirstPageButton="True" ShowNextPageButton="False"
            ShowPreviousPageButton="False" />
        <asp:NumericPagerField ButtonCount="3" />
        <asp:NextPreviousPagerField ButtonType="Button"
            ShowLastPageButton="True" ShowNextPageButton="False"
            ShowPreviousPageButton="False" />
    </Fields>
</asp:DataPager>
```

# The resulting DataPager control

![](bbox=[0.125, 0.712, 0.725, 0.752])

# Description

+   - You can use the PageSize attribute of the DataPager control to specify the number of items to display on each page.
+   - You can place a DataPager control outside of the ListView control. Then, you must set the PagedControlID attribute of the DataPager control to the ID of the ListView control you want to use it with.
+   - The NextPreviousPagerField and NumericPagerField controls also have attributes that let you change the text or image for the buttons that are displayed.