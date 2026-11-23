You see an example XML site map later in this section.

You can also use a TreeView control to display other structured data, but it really comes into its own with site maps, and gives you an alternative view of navigation information.

The navigation web server controls are shown in the following table.

| CONTROL | DESCRIPTION |
|---|---|
| SiteMapPath | Displays breadcrumb-style information, allowing users to see where they are in the structure of a site and navigate to parent areas. You can supply various templates, such as NodeStyle and CurrentNodeStyle, to customize the appearance of the breadcrumb trail. |
| Menu | Links to site map information via a SiteMapDataSource control, and enables a view of the complete site structure. The appearance of this control can be customized by templates. |
| TreeView | Allows the display of hierarchical data, such as a table of contents, in a tree structure. Tree nodes are stored in a Nodes property, with the selected node stored in SelectedNode. Several events allow for server-side processing of user interaction, including SelectedNodeChanged and TreeNodeCollapsed. This control is typically data-bound. |

# Adding a Site Map File

To provide a site map XML file for your site, you can add a site file map (.sitemap) using the Website  Add New Item... menu item. You link to site maps via providers. The default XML provider looks for a file called Web.sitemap in the root of your site, so unless you are going to use a different provider, you should accept the default filename supplied.

A site map XML file contains a root <siteMap> element containing a single <siteMapNode> element, which in turn can contain any number of nested <siteMapNode> elements.

Each <siteMapNode> element uses the attributes shown in the following table.

| ATTRIBUTE | DESCRIPTION |
|---|---|
| Title | Page title, used as the text for links in site map displays |
| url | Page location, used as the hyperlink location in site map displays |
| Roles | The user roles that are allowed to see this site map entry in menus and so on |
| description | Optional text used for tooltip pop-ups for site map displays |

When a site has a Web.sitemap file, adding a breadcrumb trail is as simple as putting the following code on your page:

```
<asp:SiteMapPath ID="SiteMapPath1" Runat="server" />
```

This will use the default provider and the current URL location to format a list of links to parent pages.

Adding a menu or tree view menu requires a SiteMapDataSource control, but again this can be very simple:

```
<asp:SiteMapDataSource ID="SiteMapDataSource1" Runat="server" />
```

When using a custom provider, the only difference is that you can supply the provider ID via a SiteMapProvider attribute. You can also remove upper levels of the menu data (such as the root Home item) using StartingNodeOffset; remove just the top-level link using ShowStartingNode="False"; start from the current location using StartFromCurrentNode="True"; and override the root node using StartingNodeUrl.