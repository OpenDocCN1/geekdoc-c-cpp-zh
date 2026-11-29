```
```csharp
bool gameover = false;
Bitmap treeImage;
List<Sprite> trees;
int treesVisible = 0;
int drawLast = 0;
Sprite hero;
int heroDir = 0;
```
```

```
```csharp
public Form1()
{
    InitializeComponent();
}
```
```

```
```csharp
private void Form1_FormClosed(object sender, FormClosedEventArgs e)
{
    gameover = true;
}
```
```

```
```csharp
private void Form1_Load(object sender, EventArgs e)
{
    this.Text = "Walk About Demo";

    //create game object
    Form form = (Form)this;
    game = new Game(ref form, 800, 600);

    //create tilemap
    level = new Level(ref game, 25, 19, 32);
    level.loadTilemap("sample.level");
    level.loadPalette("palette.bmp", 5);

    //load trees
    treeImage = game.LoadBitmap("trees64.png");
    trees = new List<Sprite>();
    for (int n = 0; n < 100; +++)
    {
        Sprite tree = new Sprite(ref game);
        tree.Image = treeImage;
        tree.Columns = 4;
        tree.TotalFrames = 32;
        tree.CurrentFrame = game.Random(31);
    }
}
```
```