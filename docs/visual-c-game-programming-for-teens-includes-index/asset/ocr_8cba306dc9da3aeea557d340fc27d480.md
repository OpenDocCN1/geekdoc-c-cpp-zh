```
//draw button border
p_game.Device.DrawRectangle(Pens.Gray, rect);

//print button label
size = p_game.Device.MeasureString(p_buttons[n].Text,
    p_fontButton);
tx = (int)(rect.X + rect.Width / 2 - size.Width / 2);
ty = rect.Y + 2;
p_game.Device.DrawString(p_buttons[n].Text, p_fontButton,
    Brushes.White, tx, ty);
}
```

# Final Example

I promised to go over the source code for a complete example before ending this chapter, so we'll do that now. There are three Dialogue demo projects that go with this chapter that you can open and study one step at a time, from the initial code to calculate distance between the characters to the opening and positioning of the dialogue window to the full user interface. Figure 11.9 shows the final GUI for the dialogue window with all of the buttons filled with sample items for purchase, while Figure 11.10 shows that the game responds to the selection after the dialogue window is closed. To save space, the using statements and the namespace will be omitted since they are now redundant.

```
public partial class Form1 : Form
{
    public struct keyStates
    {
        public bool up, down, left, right;
    }

    Game game;
    Level level;
    keyStates keyState;
    bool gameover = false;
    Character hero;
    Character vendor;
    bool talkFlag = false;
    bool talking = false;
    int drawLast = 0;
```