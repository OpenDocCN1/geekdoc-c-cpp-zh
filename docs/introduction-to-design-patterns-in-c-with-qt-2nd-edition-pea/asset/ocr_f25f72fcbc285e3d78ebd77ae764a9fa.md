+   Create a 15 puzzle with QPushButtons in a QGridLayout, as shown in Figure 9.15.

+   At the start of the game, the tiles are presented to the player in “random” order. The object of the game is to rearrange them so that they are in ascending order, with the lowest numbered tile in the upper-left corner.

+   If the player solves the puzzle, pop up a QMessageBox saying “YOU WIN!” (or something more clever).

+   Add some buttons:

+   **Shuffle**—Randomize the tiles by performing a large number (at least 50) of legal tile-slides.

+   **Quit**—Terminate the game.

![](bbox=[0.26, 0.41, 0.73, 0.54])

FIGURE 9.15 Sample 15 Puzzle

> **TIP**
> To avoid connecting a signal to a slot for each button, you can group the buttons in a QButtonGroup, which has a 1-argument signal for QAbstractButton.

> **TIP**
> Start with classes shown in Figure 9.16, and try to partition your code properly into them. The “view” classes should deal with GUI, while the “model” classes should have no QWidget code or dependency at all and deal only with the logic of the game.