The following step modifies the line styles, markers, and colors of the STATISTICAL style, creates a new style, and uses it to create Figure 3.12:

```
%modstyle(parent=statistical, name=GenderStyle, type=CIM,
colors=GraphColors("gcdata1") GraphColors("gcdata2")
green cx543005 cx9D3CD8 cx7F8FE1 cx2597FF cxa26084
cxd17800 cx47A82A cx3B8E3F cx9F9DA0 magenta, cxa26084
fillcolors=colors,
linestyles=Solid ShortDash MediumDash LongDash MediumDashShortDash
DashDashDot DashDotDot Dash LongDashShortDash Dash Dot
ThinDot ShortDashDot MediumDashDotDot,
markers=ArrowDown Asterisk Circle CircleFilled Diamond
DiamondFilled GreaterThan Hash HomeDown Ibeam Plus
Square SquareFilled Star StarFilled Tack Tilde
Triangle TriangleFilled Union X Y Z)
ods listing style=GenderStyle;
proc transreg data=sashelp.class;
model identity(weight) = class(sex / zero=none) | identity(height);
run;
```

More style elements are changed than are displayed by the graph. However, the ModStyle macro options in this example illustrate some of the flexibility that you have for changing the GraphData n elements. You can specify colors by name or by cxrrggbb value, or you can use the colors that are predefined with the style. You can specify FILLCOLORS=COLORS when you want the fill colors to match what you specified for the COLORS= option. A number of different line styles and markers are available for you to use.