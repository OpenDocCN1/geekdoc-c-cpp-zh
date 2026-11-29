```
while (view != window)
{
    view = [view superview];
    [array insertObject:view atIndex:0];
}
return array;
]
```

**Get This Recipe's Code**
To find this recipe's full sample project, point your browser to https://github.com/erica/iOS-7-Cookbook and go to the folder for Chapter 4.

# Managing Subviews

The UIView class offers numerous methods that help build and manage views. These methods let you add, order, remove, and query the view hierarchy. As shown in Figure 4-1, this hierarchy controls the order of views. Updating the way views relate to each other changes the layout your users see in the app. Here are some approaches for typical view-management tasks.

# Adding Subviews

You call addSubview: on a parent to add new subviews. This method adds a subview front-most within the parent view, placed above any existing views. To insert a subview into the view hierarchy at a particular location other than the front, the SDK offers a trio of utility methods:

+   - insertSubview:atIndex:
+   - insertSubview:aboveSubview:
+   - insertSubview:belowSubview:

These methods control where view insertion happens. The insertion can remain relative to another view, or it can move into a specific index of the subviews array. The above and below methods add subviews in front of or behind a given child, respectively. Insertion increases the index of any subsequent views and does not replace any existing views.

# Reordering and Removing Subviews

Applications often reorder and remove views as users interact with the screen. The iOS SDK offers several easy ways to do this, allowing you to change the view order and contents:

+   - Use [parentView exchangeSubviewAtIndex:i withSubviewAtIndex:j] to exchange the positions of two views.