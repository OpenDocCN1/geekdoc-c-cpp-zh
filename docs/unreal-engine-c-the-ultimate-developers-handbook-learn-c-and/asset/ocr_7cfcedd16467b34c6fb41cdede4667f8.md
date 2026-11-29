![](bbox=[0.203, 0.088, 0.793, 0.164])

# Figure 8.5: The Shape Category in the Details Panel for the Box Component

For the **Box Component**, you can change the `X`, `Y` and `Z` components of the `Box Extent` without actually scaling it (the `Transform` property is unaffected). Thus if a component were attached to the Box Component, changing the `Box Extent` would not change the size of any attached components. Change the `Z` component to 50. The `Line Thickness` property allows you to have thicker lines for the box. Change `Line Thickness` from 0.0 to 3.0.

![](bbox=[0.293, 0.371, 0.705, 0.613])

# Figure 8.6: Changing the Box Extent and the Line Thickness

The lines of the box are visible in the Blueprint **Viewport**, but they will not be visible in the game by default. In the **Details** panel, under **Rendering**, you will see two properties: `Visible`, and `Hidden in Game`.

![](bbox=[0.172, 0.743, 0.826, 0.813])

# Figure 8.7: Visible and Hidden in Game for the Box Component

These allow you to toggle whether or not you wish to see the Box Component at all ( `Visible` ) and whether or not you wish for the Box