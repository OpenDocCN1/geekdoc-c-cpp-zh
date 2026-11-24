in this example. To choose, you have to first evaluate your requirements and make a choice between flexibility of rendering and functions to implement.

# Using Alternate Rendering for Data Items

ItemTemplate is mandatory in a ListView control and indicates the template to use for each bound item. The AlternatingItemTemplate property can be used to differentiate every other item, as shown in Figure 11-3.

![](bbox=[0.18, 0.24, 0.45, 0.67])

FIGURE 11-3 A tabular layout built with the ListView control using an alternating item template.

Most of the time, the alternating item template just features the same layout as regular items but styles it differently. However, changes to the template are allowed to any extent that can keep your users happy. The following code uses a small indentation for alternating rows:

```
<AlternatingItemTemplate>
<tr>
<td>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<asp:Label runat="server" ID="lblCompany" Text='<%# Eval("CompanyName") %>' />
</td>
</tr>
```