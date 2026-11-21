![](bbox=[0.123, 0.066, 0.876, 0.416])

# FIGURE 5.15 The Object Browser.

The hierarchical relationships, icons, and actions possible within the panes are the same (therefore, we won’t rehash them here). The description pane, however, is a new concept.

> > **Note**
> > You can quickly access the MSDN help topic for any given object or member by selecting an item in the members pane and then pressing the F1 key.

# Description Pane

When an item is selected in either the Object Browser’s objects pane or the members pane, the description pane provides detailed information about the selected item. The data provided is quite extensive and includes the following:

+   * The name of the selected object
+   * The name of the parent of the selected object
+   * Code comments and inline help associated with the selected object

Where possible, the description pane embeds hyperlinks within the data that it displays to enable you to easily navigate to related items. For example, a declared property of type string might show the following description:

[Click here to view code image]

```
public string SystemContextId { set; get; }
Member of
Contoso.Fx.Integration.Specialized.ContextToken
```

Figure 5.16 shows how this property will display within the description pane. Note the use of hyperlinking: clicking the string identifier navigates to the