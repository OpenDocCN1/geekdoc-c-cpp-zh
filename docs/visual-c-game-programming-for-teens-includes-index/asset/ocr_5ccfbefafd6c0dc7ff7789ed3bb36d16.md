```
}
private Game p_game;
private Size p_mapSize = new Size(0, 0);
private Size p_windowSize = new Size(0, 0);
private int p_tileSize;
private Bitmap p_bmpTiles;
private int p_columns;
private Bitmap p_bmpScrollBuffer;
private Graphics p_gfxScrollBuffer;
private tilemapStruct[] p_tilemap;
private PointF p_scrollPos = new PointF(0, 0);
private PointF p_subtile = new PointF(0, 0);
private PointF p_oldScrollPos = new PointF(-1, -1);

public Level(ref Game game, int width, int height, int tileSize)
{
    p_game = game;
    p_windowSize = new Size(width, height);
    p_mapSize = new Size(width * tileSize, height * tileSize);
    p_tileSize = tileSize;

    //create scroll buffer
    p_bmpScrollBuffer = new Bitmap(p_mapSize.Width + p_tileSize,
        p_mapSize.Height + p_tileSize);
    p_gfxScrollBuffer = Graphics.FromImage(p_bmpScrollBuffer);

    //create tilemap
    p_tilemap = new tilemapStruct[128 * 128];
}

public tilemapStruct getTile(PointF p)
{
    return getTile((int)(p.Y * 128 + p.X));
}

public tilemapStruct getTile(int pixelx, int pixely)
{
    return getTile(pixely * 128 + pixelx);
}
```