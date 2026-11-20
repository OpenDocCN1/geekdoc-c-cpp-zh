Table 5-2 (continued)

| Field | Description |
|---|---|
| SOUTH | Defines the South region (at the bottom of the container). |
| WEST | Defines the West region (on the left side of the container). |
| EAST | Defines the East region (on the right side of the container). |
| CENTER | Defines the Center region (in the middle of the container). |

When you add a component to a panel or frame that uses the Border layout manager, you can specify the region to place the component in by using one of the BorderLayout fields, as in this example:

```
panel1.add(new JLabel("Welcome!"), BorderLayout.NORTH);
```

Here the label is added to the North region.

![](bbox=[0.15, 0.48, 0.23, 0.56])

Here are a few additional important points to know about Border layout:

+   - If you don't specify the region when you add a component, the component is placed in the center.
+   - When the Border layout manager determines the size of each region, it first determines the size for the regions on the edges: North, South, East, and West. Then it gives whatever space remains to the center.
+   - The Border layout manager automatically resizes the components in each region to completely fill the region. If you don't want that to happen, place the components in separate panels that use Flow layout and then add those panels to the Border layout regions.
+   - If you add two or more components to the same region of a Border layout panel or frame, the last one in wins the fight for space; the others aren't visible at all. To add more than one component to a region, first add the components to a panel and then add the panel to the Border layout region.

# Using Box Layout

You can use the Box layout manager to create a panel containing a single row or column of components. If the components are arranged in a single row, the box is called a *horizontal box*. If the components are stacked in a column, the box is a *vertical box*.