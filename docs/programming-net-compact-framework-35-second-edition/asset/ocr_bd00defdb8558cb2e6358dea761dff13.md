```
// Pen from a system color
Pen penCtrl = new Pen(SystemColors.ControlDark);
// Pen from a named color
Pen penRed = new Pen(Color.Red);
// Pen from an RGB value
Pen penBlue = new Pen(Color.FromArgb(0, 0, 255));
```

# 11.4.2 A Game: JaspersDots

While writing this book, we watched Paul's son, Jasper, playing a paper-and-pencil game with one of his friends. They were having so much fun that we decided to write a .NET Compact Framework version. The game was Dots, which may be familiar to some readers. In this two-person game, players take turns connecting dots that have been drawn in a grid. A player is awarded a point for drawing the last line that creates a box. We named our version of the game JaspersDots, in honor of Paul's son. The playing board for this game is drawn entirely with the following vector graphics methods:

+   - FillEllipse
+   - FillRectangle
+   - DrawLine
+   - DrawRectangle

This program provides extensive use of various Graphics objects including colors, pens, and brushes.

Figure 11.6 shows the New Game dialog box. Each player enters a name and picks a color to use for claimed squares. The default board size is 8×8, which can be overridden in the New Game dialog box (the maximum board size is 11×9).

The New Game dialog box is a simple dialog box drawn with regular controls, with one small enhancement: This dialog handles a Paint event, which draws a selection rectangle around each player's currently selected color. The set of available colors is drawn with Panel controls, five for each player. Listing 11.8 shows the source code for the event handlers for responding to the Click event for each set of Panel1 controls and to the Paint event for the New Game dialog box.