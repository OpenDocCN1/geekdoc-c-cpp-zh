![](bbox=[0.126, 0.072, 0.878, 0.342])

FIGURE 20.27 Using the designer to edit nodes in the TreeView control.

Using the Add Root and Add Child buttons, you can insert new nodes into the tree's data structure at any given nesting level. Figure 20.27 shows manually inserted nodes with test data so that you can get an idea of what the order list would look like using the company as a parent node and order instances as child nodes under the corresponding company. Each item, or node, in the TreeView consists of two parts: an image and text. The image is optional; if you want to attach an icon to a node, you start by assigning an ImageList control to the TreeView control.

# Using an ImageList

ImageList controls function as an image provider for other controls. They maintain a collection of Image objects that are referenced by their ordinal position or key within the collection. Any control that provides an ImageList property can reference an ImageList component and use its images. ListView, ToolStrip, and TreeView are some examples of controls that can leverage the ImageList component.

> **Note**
> 
> Microsoft provides a large library of images that you can use with the TreeView or any other control that requires these types of standard graphics, such as toolbars and menus. Search msdn.microsoft.com for “Visual Studio Image Library.”

An ImageList doesn’t have a visual presence on a form; in other words, you can’t see the ImageList itself. Its sole use is as a behind-the-scenes component that feeds images to other controls. Dropping an ImageList onto the designer puts an instance of the component in the component tray. You can then use the Images Collection Editor dialog box to add, edit, and remove the images hosted by the component. Changing the images associated with the image list automatically changes the images used by any controls referencing the ImageList.