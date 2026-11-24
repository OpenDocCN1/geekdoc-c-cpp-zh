| Control | Description |
| :--- | :--- |
| GridView | The GridView control provides a tabular, grid-like view of the contents of a data source. Each column represents a data source field, and each row represents a record. You can use templates to customize individual data fields, but you are forced to use the tabular representation of contents. The granularity of customizable items is the table cell. With some hard work, though, you can change the structure of the table row—for example, you can add or remove cells. You can hardly do more than this, however. Like other view controls, the GridView also fully supports two-way data binding. |

So where does the ListView control fit in this puzzle of data-bound controls? Like all the controls listed in Table 11-4, the ListView control supports two-way data binding—that is, the ability of displaying and editing the contents of the bound data source. Unlike the others, though, the ListView control provides the greatest flexibility as far as the generation of the markup is concerned. It is not limited to a single record like FormView and DetailsView are, and it is not limited to a tabular layout like the GridView is. It is essentially a repeater with rich layout capabilities (like a DataList control) and the two-way data-binding capabilities of other view controls.

# Simple Data Binding

You use the ListView control to generate any user interface that needs to be built as you iterate a collection of records. You associate data with a ListView control using the DataSource property or, better yet, using the DataSourceID property. In the former case, you explicitly provide the data and control any aspect of the binding process. The DataSourceID property connects the control to a data source component. The binding process is mostly automatic, but it works both ways—it reads and saves data. The following data source control populates a ListView control with customers who reside in the United States:

```
<asp:ObjectDataSource ID="ObjectDataSource1" runat="server"
    TypeName="DAL.CustomerRepository"
    SelectMethod="LoadByCountry"
    OldValuesParameterFormatString="original_{0}">
<SelectParameters>
    <asp:Parameter DefaultValue="USA" Name="country" />
</SelectParameters>
</asp:ObjectDataSource>
```