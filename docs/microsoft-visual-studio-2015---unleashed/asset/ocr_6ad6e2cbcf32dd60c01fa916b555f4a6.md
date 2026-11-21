# # Schema Views

Visual Studio provides five different ways to visualize/edit the information in an XML schema, delivered by three different tools. We have already covered the XML editor. Because XML schemas are verbalized using XML, the editor's functions apply just as well to schema editing as they do to document editing.

That leaves us with four remaining views implemented using two tools: the XML Schema Explorer and the XML Schema Designer. Just as you have come to expect with most explorer/designer pairs in the IDE, these two tools work hand in hand.

# ## The XML Schema Explorer

The Schema Explorer exposes a tree-view representation of schema content (see Figure 6.32). Using this explorer, you can expand any of the schema container elements to view their child elements. The toolbar on this explorer window lets you search for schema elements and change the sort order.

![](bbox=[0.306, 0.366, 0.686, 0.626])

FIGURE 6.32 The XML Schema Explorer.

Although this hierarchical view of the schema is useful in its own right, the real purpose of the explorer window is to select items to view/edit in the design window. In fact, the explorer and designer windows are inseparable pairs: closing the designer automatically closes the explorer.

# ## The XML Schema Designer

The schema design window is where all the schema editing takes place. You can edit or view a schema (or set of schemas) by dragging items from the XML Schema Explorer window onto the XML Schema Designer surface.

After you have added the schema to the design surface, the schema design window provides three different views into the schema's structure and content:

+   - The Start View is the default view. As its name implies, this is a launching page into the other views. The Start View also provides summary statistics for the XML schema (such as a count of the global elements, attributes, and types) and provides a quick and easy way to