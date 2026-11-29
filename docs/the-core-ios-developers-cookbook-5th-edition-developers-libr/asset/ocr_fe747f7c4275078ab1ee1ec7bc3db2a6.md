The rendering phase allows for complete control over the drawing of the view's UI by implementing the `drawRect:` method. When the view's display is invalidated, the method will be called, allowing for low-level drawing into the view. If the rendering needs to be changed, you can request the view to be redrawn with `setNeedsDisplay` or `setNeedsDisplayInRect:`, triggering a call to `drawRect:`.

With Auto Layout, the `constraints phase` occurs prior to the preceding phases. This phase allows for the creation or updating of Auto Layout constraints through implementation of the `updateConstraints` method. Much like the layout phase, the constraints phase can be invalidated by iOS or manually, using the similarly named and behaving `setNeedsUpdateConstraints` and `updateConstraintsIfNeeded` methods.

Importantly, any view that overrides `updateConstraints` should also call `[super updateConstraints]` as the final step before returning from the method. After the constraints phase completes, Auto Layout has appropriately calculated the frame geometry of all the subviews in the view.

When any of the above phases resolves, the next phase is triggered. The constraints phase triggers the layout phase, which triggers the rendering phase.

The progression of phases provides a somewhat unexpected opportunity. The layout phase occurs after the constraint phase has calculated and set all the frame geometry based on the assigned constraints. Once in the layout phase, you can make changes to a view's frame geometry that may contradict the directions set forth by your constraints. You can even use the constraint-generated geometry to make decisions on the final layout of a view. Since the constraints have already been calculated, changing the frame geometry will "stick" until the next constraints phase. Be careful that your layout pass does not make constraint changes and trigger an infinite loop of layout and update constraint calls.

Most of the time, these hooks are not needed. On rare occasions when they're required, the level of flexibility and control provided is empowering.

# Managing Constraints

All constraints belong to the `NSLayoutConstraint` class, regardless of how they are created. When working with constraints, you can add them to your views either by one, using `addConstraint:`, or in arrays by using the `addConstraints:` instance method (notice the s at the end of the name). In day-to-day work, you often deal with collections of constraints that are stored in arrays.

A constraint always has a natural home in the nearest common ancestor of the views involved in the constraint. A constraint must be installed on a common ancestor of every view referenced. A self-installing category method on `NSLayoutConstraint` can programmatically determine the natural and correct view for installation. This is left as an exercise for the reader.

Constraints can be added and removed at any time. The two methods, `removeConstraint:` and `removeConstraints:`, enable you to remove one or an array of constraints from a given