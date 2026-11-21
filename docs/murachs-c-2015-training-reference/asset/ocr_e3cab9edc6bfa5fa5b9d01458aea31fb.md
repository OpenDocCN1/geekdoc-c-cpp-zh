# An application with one parent form and two child forms

![](bbox=[0.152, 0.105, 0.838, 0.512])

# Properties and methods for a parent form

| Property/Method | Description |
|---|---|
| `IsMdiContainer` | At design-time, you set this property to true to indicate that the form is a parent form. |
| `ActiveMdiChild` | At runtime, you can use this property to retrieve a reference to the active child form. |
| `LayoutMdi (mdiLayout)` | At runtime, you can use this method to arrange all child forms. To do that, you can specify one of the members of the MdiLayout enumeration: Cascade, TileVertical, TileHorizontal, and so on. |

# Typical property setting for a child form

| Property | Description |
|---|---|
| `MdiParent` | At runtime, you can set this property to specify the parent form for a child form. |

# Note

+   - An MDI application can also include forms that aren’t parent or child forms. These forms are typically modal forms like the ones that you learned about in chapter 10.