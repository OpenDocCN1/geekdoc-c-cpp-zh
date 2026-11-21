# How to use the TreeView control

Figure 11-5 shows how to use the TreeView control, which must be bound to a site map data source. The table in this figure lists the attributes you're most likely to use with this control. In particular, the DataSourceID attribute specifies the ID of the data source that provides the site map data.

The other attributes let you customize the appearance and behavior of the TreeView control. For example, you can use the ExpandDepth attribute to set the number of levels that are expanded when the TreeView is first displayed. You can also use the ShowLines attribute to include lines that graphically show the tree's hierarchical structure.

The best way to learn how these attributes affect the TreeView control is to experiment with them. Like the Menu control, you can also use the Auto Format command to apply a predefined scheme and then move the styling to skin and CSS files.

# How to use the SiteMapPath control

Figure 11-5 also shows how to use the SiteMapPath control. Unlike the TreeView and Menu controls, the SiteMapPath control doesn't need to be bound to a data source. Instead, it gets the site navigation information directly from the web.sitemap file.

The attributes listed in this figure let you customize the appearance of the SiteMapPath control. In particular, you can indicate how many parent nodes to list, which direction the nodes are listed in, what text to use to separate the nodes, and whether the current page should be formatted as a link or just plain text.

Although this figure doesn't show it, the SiteMapPath control also provides other attributes that let you customize the appearance of the site map. Like the Menu and TreeView controls, you can also use the Auto Format command to apply a predefined scheme and then move the styling information to skin and CSS files.