```
{
    rx = (int)p_position.X + 6 + x * 76;
    ry = (int)p_position.Y + 278 + y * 76;
    rw = 64;
    rh = 64;
    p_buttons[index].rect = new Rectangle(rx, ry, rw, rh);
    p_buttons[index].text = index.ToString();
    index += 1;
}
}
```

```
//create left gear buttons
rx = (int)p_position.X + 6;
ry = (int)p_position.Y + 22;
p_buttons[index].rect = new Rectangle(rx, ry, rw, rh);
p_buttons[index].text = "cape";
index += 1;

ry += 76;
p_buttons[index].rect = new Rectangle(rx, ry, rw, rh);
p_buttons[index].text = "weapon 1";
BTN_RTHAND = index;
index += 1;

ry += 76;
p_buttons[index].rect = new Rectangle(rx, ry, rw, rh);
p_buttons[index].text = "ring";
index += 1;
```

```
//create center gear buttons
rx = (int)p_position.X + 82;
ry = (int)p_position.Y + 6;
p_buttons[index].rect = new Rectangle(rx, ry, rw, rh);
p_buttons[index].text = "helm";
BTN_HEAD = index;
index += 1;

ry += 76;
p_buttons[index].rect = new Rectangle(rx, ry, rw, rh);
p_buttons[index].text = "chest";
```