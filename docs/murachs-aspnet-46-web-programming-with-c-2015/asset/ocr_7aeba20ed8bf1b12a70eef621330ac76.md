# A ListView control that uses a next/previous pager

| Product ID | Name | Category | Unit Price | On Hand |
|---|---|---|---|---|
| arm01 | Freddie Arm | props | $20.95 | 200 |
| bats01 | Flying Bats | props | $69.99 | 25 |
| bl01 | Black Light | fx | $19.99 | 200 |
| cat01 | Deranged Cat | props | $19.99 | 45 |
| fog01 | Fog Machine | fx | $34.99 | 100 |
| fogj01 | Fog Juice (1qt) | fx | $9.99 | 500 |
| frank01 | Frankenstein | costumes | $39.99 | 100 |
| fred01 | Freddie | masks | $29.99 | 50 |
| head01 | Michael Head | props | $29.99 | 100 |
| head02 | Saw Head | props | $29.99 | 100 |

# The aspx code for the next/previous pager

```
<asp:DataPager ID="DataPager1" runat="server">
<Fields>
<asp:NextPreviousPagerField ButtonType="Button"
ShowFirstPageButton="True" ShowLastPageButton="True" />
</Fields>
</asp:DataPager>
```

# A numeric pager

![](bbox=[0.152, 0.545, 0.655, 0.58])

# The aspx code for the numeric pager

```
<asp:DataPager ID="DataPager1" runat="server" PageSize="4">
<Fields>
<asp:NumericPagerField />
</Fields>
</asp:DataPager>
```

# Description

+   * To provide paging for a ListView control, you use a DataPager control. To add a DataPager control to a ListView control, you can select the Enable Paging option in the Configure ListView dialog box and then select Next/Previous Pager or Numeric Pager from the drop-down list that's displayed.
+   * The DataPager control contains a Fields element that can contain two types of pager controls. The NextPreviousPagerField control can display first, previous, next, and last buttons. The NumericPagerField control can display page numbers as well as an ellipsis button if additional pages are available.
+   * You can customize the appearance of a DataPager control by adding two or more pager controls to it. See figure 16-7 for more information.