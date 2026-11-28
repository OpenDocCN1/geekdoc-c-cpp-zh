![](bbox=[0.23, 0.08, 0.77, 0.41])

Figure 6.27 A “calorie calculator” that demonstrates the use of check boxes in Scala.

Once all check boxes have been defined, we need to place them in a panel. The best way is to define a special panel that will be included in the panel that includes all components:

```
var foods = new BoxPanel(Orientation.Vertical) {
  border = CompoundBorder(TitledBorder(
    EtchedBorder, "Foods"), EmptyBorder(5, 5, 10))
  banana.background = java.awt.Color.lightGray
  ...
  contents.append(banana, watermelon, broccoli,
    coffee, cheese, veal, lamb)
  background = java.awt.Color.lightGray
}
```

The check boxes will be enclosed in a compound border (i.e., a border that allows multiple border objects) with a title drawn in etched border style. In addition, we set the color of the background of each check box as well as the color of the background of the panel. Observe how we add all the components in the panel and compare it with the way we added the button group in the same panel:

```
contents.append(banana, watermelon,...,lamb)
```