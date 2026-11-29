```
bmpTiles = new Bitmap("palette.bmp");
loadTilemapFile("level1.level*");
//create the timer
timer1 = new Timer();
timer1.Interval = 20;
timer1.Enabled = true;
timer1.Tick += new EventHandler(timer1_tick);
}
```

The key handling methods flag the appropriate property in the keyStates struct variable so the program will know when a key is being held or released.

```
private void Form1_KeyDown(object sender, KeyEventArgs e)
{
    switch (e.KeyCode)
    {
        case Keys.Up:
        case Keys.W:
            keyState.up = true;
            break;
        case Keys.Down:
        case Keys.S:
            keyState.down = true;
            break;
        case Keys.Left:
        case Keys.A:
            keyState.left = true;
            break;
        case Keys.Right:
        case Keys.D:
            keyState.right = true;
            break;
    }
}
```

```
private void Form1_KeyUp(object sender, KeyEventArgs e)
{
    switch (e.KeyCode)
    {
```