# How to use the Menu control

Figure 11-4 shows how to use the Menu control, which lets you create menus that are arranged either vertically or horizontally. Vertical menus are usually used in a sidebar alongside the content placeholder in a master page. Horizontal menus typically appear below the header and above the sidebar and content placeholder.

Each item in a menu can contain a submenu. For example, the Support submenu in this figure doesn’t appear until you hover the mouse over the Support item. The part of the menu that is always displayed is called the static menu. The submenus that appear when you hover the mouse over a menu item are called dynamic menus.

The Menu control must be bound to a site map data source by using the DataSourceID attribute. Then, the other attributes in the table in this figure let you customize the appearance of the menu. For example, the Orientation attribute determines whether the menu is arranged vertically or horizontally. And the MaximumDynamicDisplay attribute determines how many layers of dynamic submenus should be displayed.

The IncludeStyleBlock attribute determines whether a style element with the CSS that’s used to format the menu is generated. If you set the value of this attribute to False, you can customize the appearance of the menu by coding your own CSS. The easiest way to do that is to display the page in a browser with the value of this attribute set to True. Then, you can display the HTML for the page, copy the generated CSS, paste it into an external style sheet, and modify it any way you like.

As you set the properties for a Menu control, you’ll see that it includes many style properties that aren’t listed in this figure. You can set these properties to control the formatting that’s used to display the menu.

Alternatively, you can apply a predefined scheme to a Menu control by selecting Auto Format from its smart tag menu. When you select a scheme, Visual Studio generates the attributes and style elements that apply the formatting that you selected. Then, you can customize these attributes and elements any way you like.

Later, if you want to separate the formatting from the control, you can move the styling to skin and CSS files. To do that, you can use the skills that you learned in the last chapter.