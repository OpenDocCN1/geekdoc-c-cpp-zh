

```csharp
private void loadTilemapFile()
{
    //display the open file dialog
    openFileDialog1.DefaultExt = ".level*";
    openFileDialog1.Filter = "Tilemap Files|*.level*";
    openFileDialog1.Multiselect = false;
    openFileDialog1.Title = "Load Level File";
    openFileDialog1.InitialDirectory = Environment.CurrentDirectory;
    DialogResult result = openFileDialog1.ShowDialog();
    if (result != DialogResult.OK) return;
    g_filename = openFileDialog1.SafeFileName;
    this.Cursor = Cursors.WaitCursor;

    try
    {
        XmlDocument doc = new XmlDocument();
        doc.Load(g_filename);
        XmlNodeList list = doc.GetElementsByTagName("tiles");
        foreach (XmlNode node in list)
        {
            XmlElement element = (XmlElement)node;

            //read data fields
            int index = Convert.ToInt32(getElement("index", ref element));
            tilemap[index].tileNum = Convert.ToInt32(getElement("value", ref element));
            tilemap[index].data1 = getElement("data1", ref element);
            tilemap[index].data2 = getElement("data2", ref element);
            tilemap[index].data3 = getElement("data3", ref element);
            tilemap[index].data4 = getElement("data4", ref element);
            tilemap[index].collidable = Convert.ToBoolean(
                getElement("collidable", ref element));
            tilemap[index].portal = Convert.ToBoolean(
                getElement("portal", ref element));
            tilemap[index].portalX = Convert.ToInt32(
                getElement("portalx", ref element));
            tilemap[index].portalY = Convert.ToInt32(
                getElement("portaly", ref element));
            tilemap[index].portalFile = "";
        }
        redrawTilemap();
    }
    catch (Exception es)
    {
        MessageBox.Show(es.Message);
    }
    this.Cursor = Cursors.Arrow;
}

private void saveTilemapFile()
{
    if (g_filename.Length == 0)
    {
        saveTilemapFileAs();
        return;
    }

    this.Cursor = Cursors.WaitCursor;

    try
    {
        System.Data.DataSet ds;
        ds = new DataSet();

        //create xml schema
        System.Data.DataTable table;
        table = new DataTable("tiles");

        //add an autoincrement column
        DataColumn column1 = new DataColumn();
        column1.DataType = System.Type.GetType("System.Int32");
        column1.ColumnName = "tile";
        column1.AutoIncrement = true;
        table.Columns.Add(column1);

        //add index key
        DataColumn[] keys = new DataColumn[1];
        keys[0] = column1;
        table.PrimaryKey = keys;

        //tilemap data columns
        DataColumn column2 = new DataColumn();
        column2.DataType = System.Type.GetType("System.Int32");
        column2.ColumnName = "value";
        table.Columns.Add(column2);

        DataColumn data1 = new DataColumn();
        data1.DataType = System.Type.GetType("System.String");
        data1.ColumnName = "data1";
        table.Columns.Add(data1);

        DataColumn data2 = new DataColumn();
        data2.DataType = System.Type.GetType("System.String");
        data2.ColumnName = "data2";
        table.Columns.Add(data2);

        DataColumn data3 = new DataColumn();
        data3.DataType = System.Type.GetType("System.String");
        data3.ColumnName = "data3";
        table.Columns.Add(data3);

        DataColumn data4 = new DataColumn();
        data4.DataType = System.Type.GetType("System.String");
        data4.ColumnName = "data4";
        table.Columns.Add(data4);

        DataColumn column4 = new DataColumn();
        column4.DataType = System.Type.GetType("System.Boolean");
        column4.ColumnName = "collidable";
        table.Columns.Add(column4);

        DataColumn portal = new DataColumn();
        portal.DataType = System.Type.GetType("System.Boolean");
        portal.ColumnName = "portal";
        table.Columns.Add(portal);

        DataColumn portalx = new DataColumn();
        portalx.DataType = System.Type.GetType("System.Int32");
        portalx.ColumnName = "portalx";
        table.Columns.Add(portalx);

        DataColumn portaly = new DataColumn();
        portaly.DataType = System.Type.GetType("System.Int32");
        portaly.ColumnName = "portaly";
        table.Columns.Add(portaly);

        DataColumn portalfile = new DataColumn();
        portalfile.DataType = System.Type.GetType("System.String");
        portalfile.ColumnName = "portalfile";
        table.Columns.Add(portalfile);

        //copy tilemap array into datatable
        int index = 0;
        for (int n=0; n<mapSize*mapSize; n++)
        {
            DataRow row = table.NewRow();
            row["value"] = tilemap[index].tileNum;
            row["data1"] = tilemap[index].data1;
            row["data2"] = tilemap[index].data2;
            row["data3"] = tilemap[index].data3;
            row["data4"] = tilemap[index].data4;
            row["collidable"] = tilemap[index].collidable;
            row["portal"] = tilemap[index].portal;
            row["portalx"] = tilemap[index].portalx;
            row["portaly"] = tilemap[index].portaly;
            row["portalfile"] = tilemap[index].portalfile;
            table.Rows.Add(row);
            index++;
        }

        //save xml file
        table.WriteXml( g_filename );
        ds.Dispose();
        table.Dispose();
    }
    catch (Exception es)
    {
        MessageBox.Show(es.Message);
    }
    this.Cursor = Cursors.Arrow;
}
```

## 升级！

本章非常精彩，因为它展示了如何创建我们自己的自定义游戏开发工具——关卡编辑器！你现在至少对关卡编辑器的工作原理有了初步的了解，因此在创建和编辑游戏关卡时，可以根据需要对其进行修改。这是地下城爬行者游戏的基石之一！如果没有为玩家创建可探索的游戏关卡的能力，我们还能称之为 RPG 吗？瓦片地图是游戏中最重要的部分，因为它是基础——确切地说，它是*世界*，我们的角色将在其上行走。你可以创建一片广袤的沙漠或一片生机勃勃的绿色世界，并用植被、道路甚至建筑物来填充它。当然，在*地下城*里，可没有这样的奢侈！我希望你已经做好准备，去与地球深处的邪恶生物战斗，因为我们要去的地方就是那里。

## 第 7 章

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_153_0.png)

### 渲染地下城关卡

在本章中，我们将迈入一个新世界的第一步：我们将学习如何加载使用上一章开发的自定义关卡编辑器创建的游戏关卡。这个编辑器在游戏玩法方面给了我们相当大的自由度，我们将在本章中探索与游戏世界相关的一些游戏玩法可能性。你将学习基于瓦片的滚动技术，了解如何使用“部分瓦片”缓冲滚动算法创建滚动显示。我们将使用自定义关卡编辑器程序中的关卡数据来构建游戏世界。通过使用一个大约与屏幕大小相同的小型表面，将瓦片绘制到缓冲区中，以产生平滑滚动的游戏世界。由此产生的瓦片滚动引擎是地下城爬行者游戏的基础。

本章将涵盖以下内容：

- 地下城映射
- 加载并绘制地图/关卡文件
- 基于瓦片的滚动简介
- 滚动基于瓦片的游戏世界
- 每瓦片滚动
- 每像素滚动

### 地下城映射

在本章中，我们将专注于渲染单个关卡的瓦片地图，并开始通过在视口中滚动来与关卡进行交互。这使得可以使用一个更小的视口来浏览一个大型关卡。目标是尽可能将更多功能集成到单个关卡的可读性和交互性中，因为同样的功能（例如防止角色穿过固体对象）也适用于任何关卡。让游戏世界的一小部分运行起来，意味着整个游戏世界可以仅根据关卡编辑器文件由游戏引擎渲染。

这就是我们所说的数据驱动编程——数据描述应该发生什么，而源代码根据已知规则处理数据。因此，我们在这里所做的是将专业软件工程方法论应用到我们的角色扮演游戏引擎中。当你想要为游戏添加新功能，并且该功能基于关卡文件中的属性添加到引擎中时，那么你创建的每个关卡都会突然拥有该功能。例如，让我们考虑碰撞瓦片，因为这是我们不久将要讨论的功能。关卡编辑器允许我们指定哪些瓦片是可碰撞的，哪些瓦片可以穿过。可碰撞的瓦片应该阻止玩家穿过它们。或者换句话说：游戏应该防止玩家穿过地图上的可碰撞（或者说固体）瓦片。通过在编辑器中设置属性，任何瓦片都可以变成固体。(顺便说一句，我们将在下一章中深入探讨穿过关卡并测试与墙壁碰撞的内容。)

### 基于瓦片的地下城

我们将要创建的地下城应该有上一层或下一层的进入方式，较低的层级包含越来越难对付的怪物。因此，我们需要使用自己的关卡编辑器创建许多瓦片地图，而不仅仅是一个大型游戏世界（就像 Visual Basic 姐妹本书中那样）。正如你在上一章中所学，我们的瓦片地图最大尺寸为 128 瓦片宽、128 瓦片高，总分辨率为 4096x4096 像素。我们需要关注的是顶层“镇”，它应该提供玩家的基本需求，例如治疗、武器、护甲等。与镇直接相连的是地下城的第一层。因此，镇将是第 0 层，而第一层地下城将是第 1 层。在该第一层地下城的

