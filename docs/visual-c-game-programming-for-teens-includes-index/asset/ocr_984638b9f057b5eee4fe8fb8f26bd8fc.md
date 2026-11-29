```
```csharp
private void Form1_KeyDown(object sender, KeyEventArgs e)
{
    switch (e.KeyCode)
    {
        case Keys.Escape: gameover = true; break;
        case Keys.Up:
        case Keys.W: keyState.up = true; break;
        case Keys.Down:
        case Keys.S: keyState.down = true; break;
        case Keys.Left:
        case Keys.A: keyState.left = true; break;
        case Keys.Right:
        case Keys.D: keyState.right = true; break;
    }
}
```
```

```
```csharp
private void Form1_KeyUp(object sender, KeyEventArgs e)
{
    switch (e.KeyCode)
    {
        case Keys.Up:
        case Keys.W: keyState.up = false; break;
        case Keys.Down:
        case Keys.S: keyState.down = false; break;
        case Keys.Left:
        case Keys.A: keyState.left = false; break;
        case Keys.Right:
        case Keys.D: keyState.right = false; break;
        case Keys.Space: attackFlag = true; break;
    }
}
```
```

# ## More Dialogue

We need the Dialogue class again to show the results of an attack. You can now see how useful Dialogue is beyond its original intended use as a way to talk with NPCs! Granted, the window is not very attractive yet. We will need to add some more configuration options to it so the buttons look better and the height is adjusted automatically to the number of buttons in use. But, the important thing is, we have a way to interact with the player. Before using it, we need to add some new features to the Dialogue class. See, I warned you that this was likely to