
Often, you don’t want to hang up right against the superview edges. A similar constraint, “H:|-[view1]-[view2]-|”, leaves an edge inset between the edges of the superview and the start of View 1 and end of View 2 (see Figure 5-6).

These gaps follow standard IB/Cocoa Touch layout rules and have not yet been exposed in specifics via the iOS API. The inset gaps at the edges are normally slightly larger than the default view-to-view gaps. You can see the gap size differences in the view layout created from this constraint in Figure 5-6.

![](img/7fb1770b24e24978c260ab0c4aeba5d4_220_0.png)

Figure 5-6 “H:|-[view1]-[view2]-|” introduces edge insets between the views and their superviews.

If your goal is to add a flexible space between views, there’s a way to do that, too. Add a relation rule between the two views (for example, “H:|-[view1]-(>=0)-[view2]-|”) to allow the two views to retain their sizes and be separate while maintaining gaps at their edges with the superview, as shown in Figure 5-7. This rule, which equates to “at least 0 points distance,” provides a more flexible way to let the views spread out. It is recommended to use a small number here so that you don’t inadvertently interfere with a view’s other geometry rules.

These constraints are not, of course, limited to just one or two views. You can easily stick in a third, fourth, or more. Consider this constraint: “H:|-[view1]-[view2]-(>=5)-[view3]-|”. It adds a third view, separated from the other two views by a flexible space. Figure 5-8 shows what this might look like.

![](img/7fb1770b24e24978c260ab0c4aeba5d4_221_0.png)

Figure 5-7 “H:|-[view1]-(>=0)-[view2]-|” uses a flexible space between the two views, allowing them to separate, while maintaining their sizes.

![](img/7fb1770b24e24978c260ab0c4aeba5d4_221_1.png)

Figure 5-8 “H:|-[view1]-[view2]-(>=5)-[view3]-|” demonstrates a rule that includes three views.

## Predicates

The last two examples in the previous section uses relationship rules with comparisons. These are also called predicates, an affirmation of the way a relation works between view elements. Predicates appear in parentheses. For example, you might specify that the size of a view is at least 50 points by using the following format:

```
[view1(>=50)]
```

This predicate relates to a single view. Notice that it is included within the view's square brackets rather than as part of a connection between views. You're not limited to a single request. For example, you might use a similar approach to let a view's size range between 50 and 70 points. When adding compound predicates, separate the parts of your rule with commas:

```
[view1(>=50, <=70)]
```

Relative relation predicates allow your views to grow. If you want your view to expand across a superview, tell it to size itself to some value greater than zero. The following rule stretches a view horizontally across its superview, allowing only for edge insets at each side:

```
H:|-[view1(>=0)]-|
```

Figure 5-9 shows what this constraint looks like when rendered.

![](img/7fb1770b24e24978c260ab0c4aeba5d4_222_0.png)

Figure 5-9 “H:|-[view1(>=0)]-|” adds a flexibility predicate to the view, letting it stretch across its parent. Edge insets offset it slightly from the superview's sides.

When using an equality relationship (==), you can skip the double-equals in your format predicates. For example, [view1(==120)] is equivalent to [view1(120)], and [view1]-(=50)-[view2] is the same as [view1]-50-[view2].

## Metrics

When you don't know a constant's value (like 120 or 50) a priori, use a metrics dictionary to provide the value. This dictionary is passed as one of the parameters to the constraint creation method. Here is an example of a format string that uses a metric stand-in:

```
[view1(>=minwidth)]
```

The minwidth stand-in must map to an NSNumber value in the passed metric dictionary. For more examples of metric use, refer to Recipe 5-2’s constrainSize: method. It demonstrates how to use metrics, using values as an associated dictionary in its constraints.

## View-to-View Predicates

Predicates aren’t limited to numeric constants. You can relate a view’s size to another view, for example, to ensure that it’s no bigger than that view in the layout. This example limits View 2’s extent to no bigger than that of View 1, along the axis that the constraint is currently using:

```
[view2-(<=view1)]
```

You can’t do a lot more with format strings and view-to-view comparisons. If you want to establish more complex relationships, like those between centers, tops, and heights, skip the visual format strings and use the item constraint constructor instead.

## Priorities

Each constraint may specify an optional priority by adding an at sign (@) and a number or metric. For example, you can say that you want a view to be 500 points wide but that the request has a relatively low priority:

```
[view1(500@10)]
```

You place priorities after predicates. Here’s an example of a layout format string with an embedded priority:

```
[view1]->(=500@30)-[view2]
```

## Format String Summary

Table 5-2 summarizes format string components used to create constraints with the constraintsWithVisualFormat:options:metrics:views: class method of NSLayoutConstraint.

| Type | Format | Example |
| :--- | :--- | :--- |
| Horizontal or vertical arrangement | H: V: | V: [view1]-15-[view2] Puts View 2’s top 15 points below View 1’s bottom. |
| Views | [item] | [view1] The view bindings dictionary matches the bracketed name to a view instance. |
| Superview | [item] | H: [view1] Make View 1's width size to that of the superview. |
| Relations | == <= >= | H: [view1]-(>=20)-[view2] Set View 2's leading edge at least 20 points from View 1's trailing edge. |
| Metrics | metric | H: [view1(==someWidth)] V: [view1]-mySpacing-[view2] Metrics are keys. someWidth and mySpacing must map to NSNumber values in the passed metrics dictionary. |
| Flush alignment | [item][item] | H: [view1][view2] Sets View 1's trailing edge flush with View 2's leading edge. |
| Flexible space | [item]->(>=0)-[item] | [view1]->(>=0)-[view2] Views can stretch apart as needed, "at least zero points apart." |
| Fixed space | [item]-[item] | [view1]-[view2] Leave a small system-defined fixed space (8 points) between the two views. |
| Custom fixed space | [item]-gap-[item] | V: [view1]-20-[view2] Set View 1's bottom 20 points from view 2's top. |
| Fixed width or height | [item(size)] [item(==size)] | [view1(50)] Set View 1's extent to exactly 50 points along this axis. |
| Minimum and maximum width/height | [item(>=size)] [item(<=size)] | [view1(>=50)] [view1(<=50)] Limit View 1's minimum or maximum size for this axis. |
| Match width/height with another view | [item(==item)] [item(<=item)] [item(>=item)] | [view1(==view2)] Matches View 1 to View 2's size along the axis. |
| Flush with superview | [item] | V: [view1] Set View 1's top flush with the superview's top. |
| Inset from superview | -[item]-[item]- | H: \|-20-[view1] Place a fixed space (20 points) between the superview and View 1 along this axis. |
| Custom inset from superview | -gap-[item]-[item]-gap-\| | H: \|-15-[view1] Insets the view from the superview by 15 points on the leading edge. |
| Priority (from 0 to 1000) | @value | [view1(<=500@20)] Gives View 1 a maximum size of 500 points along this axis, with a very low priority (20). |

## Aligning Views and Flexible Sizing

It is supremely easy to align views with constraints:

- The four format strings "H:[self]*", "H:[self]|*", "V:[self]*", and "V:[self]|*", respectively, produce left, right, top, and bottom alignment.
- Add a predicate with a sizing relation, and these format strings become stretch to left, stretch to right, and so on: "H:[self(<=0)]*", "H:[self(>=0)]|*", "V:[self(<=0)]*", and "V:[self(>=0)]|*".
- A second vertical pipe adds full-axis resizing, allowing views to stretch from left to right or top to bottom: "H:[self(<=0)]|*" or "V:[self(<=0)]|*".
- Add edge indicators to inset the stretches: "H:|-[self(<=0)]-*" or "V:|-[self(>=0)]-*".

## Constraint Processing

The display of a view's content proceeds through multiple phases. Prior to Auto Layout, two phases were provided: the layout phase and the rendering phase. Auto Layout augments the traditional two phases by inserting a third phase to kick off the process—the constraint phase.

The layout phase allows a developer to modify the frame geometry of the view's subviews by implementing the `layoutSubviews` method. When iOS determines the view's layout to be invalid, this method will be called, and you can update the manual layout of your subviews. You can also request a relayout by calling `setNeedsLayout` or `layoutIfNeeded`. The first method is a polite request that allows iOS to coalesce multiple layout requests and call `layoutSubviews` at an appropriate time in the future. The second method is more demanding, resulting in a nearly immediate call to `layoutSubviews`.
