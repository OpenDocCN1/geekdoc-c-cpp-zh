```
button <- item$widget()
```

Qt provides the methods removeItem and removeWidget to remove an item or widget from a layout:

```
layout$removeWidget(button)
```

Although the widget is no longer managed by a layout, its parent widget is unchanged. The widget will not be destroyed (removed from memory) as long as it has a parent. Thus, to destroy a widget, we should set the parent of the widget NULL using setParent:

```
button$setParent(NULL)
```

# Size and space negotiation

The allocation of space to child widgets depends on several factors. The Qt documentation for layouts spells out the steps well:1

+   1. All the widgets will initially be allocated an amount of space in accordance with their sizePolicy and sizeHint.
+   
+   2. If any of the widgets have stretch factors set, with a value greater than zero, then they are allocated space in proportion to their stretch factor.
+   
+   3. If any of the widgets have stretch factors set to zero they will get more space only if no other widgets want the space. Of these, space is allocated to widgets with an expanding size policy first.
+   
+   4. Any widgets that are allocated less space than their minimum size (or minimum size hint if no minimum size is specified) are allocated this minimum size they require. (Widgets don't have to have a minimum size or minimum size hint, in which case the stretch factor is their determining factor.)
+   
+   5. Any widgets that are allocated more space than their maximum size are allocated the maximum size space they require. (Widgets do not have to have a maximum size, in which case the stretch factor is their determining factor.)

Every widget returns a size hint to the layout from the sizeHint method/property. The interpretation of the size hint depends on the sizePolicy property. The size policy is an object of class QSizePolicy.

<http://doc.qt.nokia.com/4.7/layout.html>