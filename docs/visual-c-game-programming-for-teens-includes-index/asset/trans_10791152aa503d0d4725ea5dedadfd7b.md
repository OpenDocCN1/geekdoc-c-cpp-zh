

```csharp
public int DropGoldMin
{
    get { return p_dropGold1; }
    set { p_dropGold1 = value; }
}

public int DropGoldMax
{
    get { return p_dropGold2; }
    set { p_dropGold2 = value; }
}

public Sprite GetSprite
{
    get
    {
        switch (p_state)
        {
            case AnimationStates.Walking:
                return p_walkSprite;
            case AnimationStates.Attacking:
                return p_attackSprite;
            case AnimationStates.Dying:
                return p_dieSprite;
            default:
                return p_walkSprite;
        }
    }
}

public PointF Position
{
    get { return p_position; }
    set { p_position = value; }
}

public float X
{
    get { return p_position.X; }
    set { p_position.X = value; }
}

public float Y
{
    get { return p_position.Y; }
    set { p_position.Y = value; }
}

public int Direction
{
    get { return p_direction; }
    set { p_direction = value; }
}

public AnimationStates AnimationState
{
    get { return p_state; }
    set { p_state = value; }
}

public void Draw()
{
    int startFrame, endFrame;
    switch (p_state)
    {
        case AnimationStates.Walking:
            p_walkSprite.Position = p_position;
            if (p_direction > -1)
            {
                startFrame = p_direction * p_walkColumns;
                endFrame = startFrame + p_walkColumns - 1;
                p_walkSprite.AnimationRate = 30;
                p_walkSprite.Animate(startFrame, endFrame);
            }
            p_walkSprite.Draw();
            break;
        case AnimationStates.Attacking:
            p_attackSprite.Position = p_position;
            if (p_direction > -1)
            {
                startFrame = p_direction * p_attackColumns;
                endFrame = startFrame + p_attackColumns - 1;
                p_attackSprite.AnimationRate = 30;
                p_attackSprite.Animate(startFrame, endFrame);
            }
            p_attackSprite.Draw();
            break;
        case AnimationStates.Dying:
            p_dieSprite.Position = p_position;
            if (p_direction > -1)
            {
                startFrame = p_direction * p_dieColumns;
                endFrame = startFrame + p_dieColumns - 1;
                p_dieSprite.AnimationRate = 30;
                p_dieSprite.Animate(startFrame, endFrame);
            }
            p_dieSprite.Draw();
            break;
    }
}

private string getElement(string field, ref XmlElement element)
{
    string value = "";
    try
    {
        value = element.GetElementsByTagName(field)[0].InnerText;
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex.Message);
    }
    return value;
}

public bool Load(string filename)
{
    try
    {
        //open the xml file
        XmlDocument doc = new XmlDocument();
        doc.Load(filename);
        XmlNodeList list = doc.GetElementsByTagName("character");
        XmlElement element = (XmlElement)list[0];

        //read data fields
        string data;
        p_name = getElement("name", ref element);
        p_class = getElement("class", ref element);
        p_race = getElement("race", ref element);
        p_desc = getElement("desc", ref element);

        data = getElement("str", ref element);
        p_str = Convert.ToInt32(data);

        data = getElement("dex", ref element);
        p_dex = Convert.ToInt32(data);

        data = getElement("sta", ref element);
        p_sta = Convert.ToInt32(data);

        data = getElement("int", ref element);
        p_int = Convert.ToInt32(data);

        data = getElement("cha", ref element);
        p_cha = Convert.ToInt32(data);

        data = getElement("hitpoints", ref element);
        p_hitpoints = Convert.ToInt32(data);

        data = getElement("anim_walk_filename", ref element);
        p_walkFilename = data;

        data = getElement("anim_walk_width", ref element);
        p_walkSize.Width = Convert.ToInt32(data);

        data = getElement("anim_walk_height", ref element);
        p_walkSize.Height = Convert.ToInt32(data);

        data = getElement("anim_walk_columns", ref element);
        p_walkColumns = Convert.ToInt32(data);

        data = getElement("anim_attack_filename", ref element);
        p_attackFilename = data;

        data = getElement("anim_attack_width", ref element);
        p_attackSize.Width = Convert.ToInt32(data);

        data = getElement("anim_attack_height", ref element);
        p_attackSize.Height = Convert.ToInt32(data);

        data = getElement("anim_attack_columns", ref element);
        p_attackColumns = Convert.ToInt32(data);

        data = getElement("anim_die_filename", ref element);
        p_dieFilename = data;

        data = getElement("anim_die_width", ref element);
        p_dieSize.Width = Convert.ToInt32(data);

        data = getElement("anim_die_height", ref element);
        p_dieSize.Height = Convert.ToInt32(data);

        data = getElement("anim_die_columns", ref element);
        p_dieColumns = Convert.ToInt32(data);

        data = getElement("dropgold1", ref element);
        p_dropGold1 = Convert.ToInt32(data);

        data = getElement("dropgold2", ref element);
        p_dropGold2 = Convert.ToInt32(data);
    }
    catch (Exception ex)
    {
        MessageBox.Show(ex.Message);
        return false;
    }

    //create character sprites
    try
    {
        if (p_walkFilename != "")
        {
            p_walkSprite = new Sprite(ref p_game);
            p_walkSprite.Image = LoadBitmap(p_walkFilename);
            p_walkSprite.Size = p_walkSize;
            p_walkSprite.Columns = p_walkColumns;
            p_walkSprite.TotalFrames = p_walkColumns * 8;
        }

        if (p_attackFilename != "")
        {
            p_attackSprite = new Sprite(ref p_game);
            p_attackSprite.Image = LoadBitmap(p_attackFilename);
            p_attackSprite.Size = p_attackSize;
            p_attackSprite.Columns = p_attackColumns;
            p_attackSprite.TotalFrames = p_attackColumns * 8;
        }

        if (p_dieFilename != "")
        {
            p_dieSprite = new Sprite(ref p_game);
            p_dieSprite.Image = LoadBitmap(p_dieFilename);
            p_dieSprite.Size = p_dieSize;
            p_dieSprite.Columns = p_dieColumns;
            p_dieSprite.TotalFrames = p_dieColumns * 8;
        }
    }
    catch (Exception ex)
    {
        MessageBox.Show(ex.Message);
        return false;
    }
    return true;
}

private Bitmap LoadBitmap(string filename)
{
    Bitmap bmp = null;
    try
    {
        bmp = new Bitmap(filename);
    }
    catch (Exception ex) { }
    return bmp;
}
```

动画角色美术资源

现在，我想讨论如何为本游戏准备精灵。每个精灵在每种动画类型所用的帧数以及可用的动画类型方面都略有不同。我在游戏中使用的所有角色精灵都包含完整的八方向行走动画序列，以及使用武器攻击的帧。有些精灵有死亡动画，有些则有奔跑和下落动画。通常，为了使游戏尽可能保持一致，你会使用对于游戏中发生的关键动画具有完全相同动画帧数的角色精灵，这样在切换角色职业时无需更改任何源代码。但由于我们的编辑器将精灵数据存储在角色数据文件中，我们无需担心保持所有动画统一。图 10.2 显示了圣骑士角色的行走动画精灵集。

Reiner's Tilesets 的源美术资源并非这种格式，而是将每个动画帧存储在单独的位图文件中。将这些帧合并为精灵动画表的最简单方法是使用 Cosmigo 的 Pro Motion 精灵动画程序。由于 Pro Motion 在处理单一动画条带时效果最佳，我决定导入角色行走动画在所有八个方向上的每组位图。使用 Pro Motion，我将所有 64 帧动画转换为单个精灵表。

没有什么能比得上实验，因此由你使用 Reiner's Tilesets（及其他来源）提供的免费精灵来增强地下城爬行者游戏，以满足你自己的需求。本书只能做到这么多

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_273_0.png)

图 10.2
圣骑士精灵的行走动画。

因此，我想在此尽可能多地为你提供工具、技巧和窍门！www.reinerstilesets.de 上有成千上万的精灵和图块可供你用于自己的游戏！对于你可能想添加到 RPG 中的任何东西，都有相应的精灵！

本章讨论的所有角色和怪物都经过非常谨慎的选择，因为我们为它们都有可用的美术资源。通常，当一款游戏从零开始设计时，游戏设计师不会将自己局限于现有的美术资源，因为在游戏开发之前根本不存在任何美术资源。但在我们的情况中，我们拥有 Reiner Prokein (www.reinerstileset.de) 提供的所有这些美术资源。我强烈建议你开始

