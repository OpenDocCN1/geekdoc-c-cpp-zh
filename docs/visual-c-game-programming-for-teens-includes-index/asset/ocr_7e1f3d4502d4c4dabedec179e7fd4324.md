![](bbox=[0.106, 0.102, 0.693, 0.432])

Figure 4.3 The Collision demo program demonstrates bounding rectangle collision testing.

# Form1 Class

Both the game loop and gameplay code are found in the Form source code file Form1.cs. When you create the new project, Form1 will be added automatically, so you can open the source code for it and enter this code. Add Game.cs and Sprite.cs to the project, grab the bitmap files, and watch it run. The collision-specific code is highlighted in bold.

```
using System;
using System.Drawing;
using System.Windows.Forms;
using RPG;

namespace Collision_Demo
{
    public partial class Form1 : Form
    {
        Game game;
        bool p_gameOver = false;
        int p_startTime = 0;
```