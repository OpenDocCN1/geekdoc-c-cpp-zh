apps such as Tweetbot (http://tapbots.com). Recipe 9-7 builds an action row table featuring a pair of buttons in each of its drawers (see Figure 9-9). When tapped, the Title button sets the title on the navigation bar to the cell text; the Alert button displays the same string in a pop-up alert. iOS developer Bilal Sayed Ahmad (@Demonic_BLITZ on Twitter) suggested adding this recipe to the Cookbook, and this code is inspired from a sample project he created.

![](bbox=[0.25, 0.22, 0.65, 0.64])

Figure 9-9 Action rows offer cell-specific actions that slide open when a user selects a cell. In this example, the user has tapped the Romeo cell and disclosed a hidden drawer with the Title and Alert buttons.

Recipe 9-7 works by adding a phantom cell to its table view. All other cells adjust around its presence. The implementation starts by adjusting the method that reports the number of rows per section. The drawer lives at actionRowPath. When the phantom cell is present, the number of cells increases by one. When it is hidden, the data source simply reports the normal count of its items.

The viewDidLoad method registers two cell types: one for standard rows and one for the action row. The data source returns a custom cell when passed a path it recognizes as the custom index.