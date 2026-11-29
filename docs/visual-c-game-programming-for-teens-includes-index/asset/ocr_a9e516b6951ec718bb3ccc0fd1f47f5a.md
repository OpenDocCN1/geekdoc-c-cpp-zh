```
int tx, ty;

//draw background
p_game.DrawBitmap(ref p_bg, p_position.X, p_position.Y);
p_game.Device.DrawRectangle(new Pen(Color.Gold, 2), p_position.X - 1,
    p_position.Y - 1, p_bg.Width + 2, p_bg.Height + 2);

//print player stats
int x = 400;
int y = (int)p_position.Y;
int ht = 26;
Print(x, y, p_game.Hero.Name, Brushes.Gold);
y += ht + 8;
PrintRight(660, y, p_game.Hero.Level.ToString(), Brushes.Light-
Green);
Print(x, y, "Level", Brushes.LightGreen);
y += ht;
PrintRight(660, y, p_game.Hero.Experience.ToString(),
    Brushes.LightBlue);
Print(x, y, "Experience", Brushes.LightBlue);
y += ht + 8;
PrintRight(660, y, p_game.Hero.STR.ToString(), Brushes.LightGreen);
Print(x, y, "Strength", Brushes.LightGreen);
y += ht;
PrintRight(660, y, p_game.Hero.DEX.ToString(), Brushes.LightBlue);
Print(x, y, "Dexterity", Brushes.LightBlue);
y += ht;
PrintRight(660, y, p_game.Hero.STA.ToString(), Brushes.LightGreen);
Print(x, y, "Stamina", Brushes.LightGreen);
y += ht;
PrintRight(660, y, p_game.Hero.INT.ToString(), Brushes.LightBlue);
Print(x, y, "Intellect", Brushes.LightBlue);
y += ht;
PrintRight(660, y, p_game.Hero.CHA.ToString(), Brushes.LightGreen);
Print(x, y, "Charisma", Brushes.LightGreen);
y += ht + 8;
PrintRight(660, y, p_game.Hero.Gold.ToString(),
    Brushes.LightGoldenrodYellow);
Print(x, y, "Gold", Brushes.LightGoldenrodYellow);
y += ht;
```