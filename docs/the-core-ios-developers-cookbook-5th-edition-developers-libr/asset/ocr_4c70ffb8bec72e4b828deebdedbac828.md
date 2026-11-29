![](bbox=[0.26, 0.1, 0.74, 0.35])

Figure 5-4 "H: [view1] -30- [view2]" uses a fixed-size gap of 30 points, producing a noticeably wider space.

The format "H: [view1] - [view2] " specifies a horizontal layout that starts with the superview. The superview is immediately followed by the first view, then a spacer, the second view, and then the superview, which you can see in Figure 5-5.

This constraint left-aligns View 1 and right-aligns View 2 with the superview. To accomplish this, something has to give. Either the left view or the right view must resize to meet these constraints. When we ran the test app for this edition, it happened to be View 1 that adjusted, which is what you see in Figure 5-5. In the previous edition, it happened to be View 2.

![](bbox=[0.26, 0.6, 0.74, 0.85])

Figure 5-5 "H: [view1] - [view2] |" tells both views to hug the edges of their superview. With a fixed-size gap between them, at least one of the views must resize to satisfy the constraint.