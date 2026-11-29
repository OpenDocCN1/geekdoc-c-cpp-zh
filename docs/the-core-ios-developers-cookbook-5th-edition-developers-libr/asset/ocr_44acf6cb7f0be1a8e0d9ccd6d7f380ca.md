```
```
"*<NSAutoresizingMaskLayoutConstraint:0x6bb6e90 h=--& v=--&
UILabel:0x6bb3730.midY ==",
 "*<NSLayoutConstraint:0x6bb6e8c0 UILabel:0x6bb3730.centerY ==
UIView:0x6baef20.centerY>"
```
```

If you get a message like this, most likely, you have forgotten to switch off translatesAutoresizingMaskIntoConstraints for one of your views. If you see an NSAutoresizingMaskLayoutConstraint listed, and it's associated with, for example, a UILabel that you're laying out (as is the case here), this is a big hint about where your problem lies. The two constraints that are causing the issue are highlighted in the preceding snippet.

In other cases, you might have required constraints that are simply in conflict with each other because one contradicts what the other one is saying. In the dump above, constraints required a view be both center-aligned and left-aligned. To keep going, the layout system had to make a choice. It decided to cancel the y-centering requirement, allowing the view to align with the top of its parent:

```
```
Will attempt to recover by breaking constraint:
<NSLayoutConstraint:0x6e94250 UILabel:0x6bb90e0.centerY ==
UIView:0x6b85a50.centerY>
```
```

Although constraint dumps can be scary, certain strategies lend a hand. First, when working in code, develop your layout a little at a time. This helps you determine when things start to break. Second, consider using the macros from the upcoming Listing 5-1. There's no reason to clutter up your code with "align with supervision" and "set size to b y m" over and over again. Finally, if you're not required to set your constraints in code, consider using the IB tools provided to make your visual layout life easier.

# # Recipe: Describing Constraints

When developing and debugging constraints, you may find it useful to produce human-readable descriptions of arbitrary NSLayoutConstraints. Recipe 5-6 builds concise strings that describe constraints as equations, as follows:

+   - (1000) [UILabel:6b32a0].right <= [self].right
+   - (750) [self].width == ([self].height * 1.778)
+   - (750) [UILabel:6bb32a0].leading == ([UILabel:6ed7e70].trailing + 60.000)

This recipe transforms constraint instances into these textual presentations. It does so in the context of the view whose constraints are being considered (and hence the references to self and supervision, in addition to specific subviews that are listed by class and memory address).

Notice that not every constraint includes two items. A constraint may refer only to itself (as in the second example, which sets its width as a multiplier of its height). In these cases, the item2 property is invariably nil.