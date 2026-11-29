```
Listing 4-1 To-Do List View Hierarchy
-- [1] UILayoutContainerView
    --- (2) UINavigationTransitionView
    ---- [3] UIViewControllerWrapperView
    ------ [4] UITableView
    -------- [5] UITableViewWrapperView
    ---------- [6] UITableViewCell
    ------------ [7] UITableViewCellScrollView
    -------------- [8] UIWrapperViewContentView
    ---------------- [9] UILabel
    ---------------- [8] UITableViewCellDetailDisclosureView
    ---------------- [9] UIButton
    -------------- [10] UIImageView
    ------------ [9] UIImageView
    -------- [6] UITableViewCell
    ------------ [7] UITableViewCellScrollView
    -------------- [8] UIWrapperViewContentView
    ---------------- [9] UILabel
    ---------------- [8] UITableViewCellDetailDisclosureView
    ---------------- [9] UIButton
    -------------- [10] UIImageView
    ------------ [9] UIImageView
    ------ [5] UIImageView
    ------ [5] UIImageView
-- [2] UINavigationBar
    --- (3) _UINavigationBarBackground
    ---- [4] _UIBackdropView
    ------ [5] _UIBackdropEffectView
    ---- [5] UIImageView
    --- [3] UIImageView
    --- [3] UINavigationItemView
    ---- [4] UILabel
    --- [3] UINavigationButton
    ---- [4] UIButtonLabel
    --- [3] UINavigationButton
    ---- [4] UIButtonLabel
    ---- [3] _UINavigationBarBackIndicatorView
```

# Recipe: Recovering a View Hierarchy Tree

Each view knows both its parent (aView.superview) and its children (aView.subviews). You can build a view tree, like the one shown in Listing 4-1, by recursively walking through a view’s subviews. Recipe 4-1 builds a visual tree by noting the class of each view and increasing the indentation level every time it moves down from a parent view to its children. The results are stored in a mutable string and returned to the calling method.