# How to expose a public property in a master page

Another way to provide content on a master page that can be overridden by a content page is to use public properties. For instance, you can use a public property for an h1 element that will be displayed at the top of every page. Then, the content pages can override the value in this h1 element. This helps to insure that there will be an h1 heading at the top of every page, which is one of the principles of search engine optimization.

To expose a public property in a master page, you can use the technique in figure 9-7. The example in this figure only provides a way to set the text of the h1 element, but you can also provide a get accessor for getting the value of an exposed property. In this example, the content pages only need to set the heading’s text, so the property on the master page is a write-only property.

When you use public properties, you can expose properties of the master page itself, such as its width. You can expose entire server controls, such as a message label. And you can expose individual properties of a server control, such as the Text property of a message label. In general, you should expose only what you’re going to work with. So, if all you need to do is change a label’s text, you should expose only the Text property, not the entire label control.

# How to access a public property from a content page

The easiest way to access a master page’s public properties from a content page is by adding a MasterType directive to the content page as shown in figure 9-7. Then, you use the TypeName or VirtualPath attribute to specify the type of object that’s returned by the content page’s Master property. In this example, the master page is Site.master, so its type is Site. As a result, you either add Site in the TypeName attribute, or you add the path to the master page in the VirtualPath attribute. Either option will work, but Visual Studio provides IntelliSense for the VirtualPath attribute.

After you add the MasterType directive, you can work with the content page’s Master property to access any public property on the master page, as shown in this figure. Here, the HeaderText property is being updated to the heading that will be displayed at the top of the page, “Your Shopping Cart”.

You should also know that you can work with the content page’s Master property even if you don’t add a MasterType directive. In that case, though, the Master property will return an object of type Master, and you’ll need to cast it to the specific type you want to work with, like this:

```
MasterPage mp = (Site)Master;
```

To avoid this awkward bit of casting, you’ll usually want to use the MasterType directive.