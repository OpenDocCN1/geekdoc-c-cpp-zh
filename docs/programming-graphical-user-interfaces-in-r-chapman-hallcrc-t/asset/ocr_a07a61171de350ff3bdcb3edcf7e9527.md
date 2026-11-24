will illustrate that once again. When simultaneous horizontal and vertical alignment of child components is desired, the tkgrid function can be used to manage the components.1

A GUI may use a mix of pack and grid to manage the child components, but all immediate siblings in the widget hierarchy must be managed the same way. Mixing the two will typically result in a lockup of the R session.

# Pack

We have illustrated how tkpack can be used to manage how child components are viewed within their parent. The basic usage tkpack(child) will pack in the child components from top to bottom. There are many options to adjust this default behavior.

The side option can take a value of "left", "right", "top" (default), or "bottom" to adjust where the children are placed. Unlike GTK+ or Qt, where boxes are packed in just one direction, these can be mixed and matched, but sticking to just one direction is typical, with nested frames to give additional flexibility.

# before, after

The before and after options can be used to place the child before or after another component. These are used as with tkpack(child1, after = child2). The object child2 can be an R object or its ID.

# forget

Child components can be forgotten by the window manager, unmapping them but not destroying them, with the tkpack forget subcommand, or the convenience function tkpack.forget. Example 20.5 shows a usage. After a child component is removed this way, it can be replaced in the GUI using a geometry manager.

# Introspection

The subcommand tkpack slaves will return a list of the child components packed into a frame. Coercing these return values to character via as.character will produce the IDs of the child components. The subcommand tkpack info will provide the packing info for a child.

These commands are illustrated below, where we show how we might implement a ticker tape effect, where words scroll to the left.

```
window <- tktoplevel()
frame <- ttkframe(window, padding = c(3,3,12,12))
```