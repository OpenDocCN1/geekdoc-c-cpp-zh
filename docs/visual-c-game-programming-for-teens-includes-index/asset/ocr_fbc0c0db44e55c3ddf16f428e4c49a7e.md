```
Application.Exit();
break;
case Keys.Up:
case Keys.W:
    keyState.up = false;
    break;
case Keys.Down:
case Keys.S:
    keyState.down = false;
    break;
case Keys.Left:
case Keys.A:
    keyState.left = false;
    break;
case Keys.Right:
case Keys.D:
    keyState.right = false;
    break;
}
}

private void loadTilemapFile(string filename)
{
    try
    {
        XmlDocument doc = new XmlDocument();
        doc.Load(filename);
        XmlNodeList nodelist = doc.GetElementsByTagName("tiles");
        foreach (XmlNode node in nodelist)
        {
            XmlElement element = (XmlElement)node;
            int index = 0;
            int value = 0;
            string data1 = "";
            bool collidable = false;
            //read tile index #
```