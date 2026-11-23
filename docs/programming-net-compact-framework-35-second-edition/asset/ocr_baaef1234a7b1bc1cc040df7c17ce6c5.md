```
// Player 2
// What is the current player 2 panel?
switch(Color2)
{
    case 0:
    panel = panelA;
    break;
    case 1:
    panel = panelB;
    break;
    case 2:
    panel = panelC;
    break;
    case 3:
    panel = panelD;
    break;
    case 4:
    panel = panelE;
    break;
}
clr2 = panel.BackColor;

// Draw a rectangle around the color selected by player 2.
rc = new Rectangle(panel.Left - 3,
    panel.Top - 3,
    panel.Width + 5,
    panel.Height + 5);
e.Graphics.DrawRectangle(penBlack, rc);
rc.Inflate(1, 1);
e.Graphics.DrawRectangle(penBlack, rc);
rc.Inflate(1, 1);
e.Graphics.DrawRectangle(penBlack, rc);
}
```

There is a bug in Visual Studio .NET that affects C# programmers. The bug is that event events for certain controls do not appear in the Designer. You can, however, add an event handler manually. Inside the Visual Studio code editor, you type the control name, the event name, and the += operator, and IntelliSense helps by providing the rest.

In our JaspersDots game, we found that the Designer did not support the Click event for Panel controls. To create Click event handlers for the Panel controls in the New Game dialog box, we manually typed in event handler names, which IntelliSense completed for us. The resulting code appears in Listing 11.9.