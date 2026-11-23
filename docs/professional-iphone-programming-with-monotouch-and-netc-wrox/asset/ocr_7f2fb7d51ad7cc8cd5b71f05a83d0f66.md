# LISTING 6-2: Grouped data table (Tables03\Main.cs)

```
```csharp
private class MyTableViewSource : UITableViewSource
{
    private AppDelegate app;
    private List<string> sectionTitles;
    private SortedDictionary<string, List<Element>> sectionElements
        = new SortedDictionary<string, List<Element>>();

    public MyTableViewSource (AppDelegate appDelegate, List<Element> list)
    {
        sectionTitles = (from c in list
                         select c.StartsWith).Distinct().ToList();
        sectionTitles.Sort();

        foreach (var c in list)
        {
            // 'group' elements together into alphabet
            // int sectionNum = sectionTitles.IndexOf(c.StartsWith);
            if (sectionElements.ContainsKey(sectionNum))
                sectionElements[sectionNum].Add(c);
            else
                sectionElements.Add(sectionNum, new List<Element> (c));
        }

        app = appDelegate;
    }

    public override int NumberOfSections (UITableView tableView)
    {
        // ie. 26 if you were using the English alphabet
        return sectionTitles.Count;
    }

    public override string TitleForHeader (UITableView tableView, int section)
    {
        // ie. "A", "B", "C", etc if you were using the alphabet,
        // but could also be a word/heading
        return sectionTitles[section];
    }

    public override int RowsInSection (UITableView tableview, int section)
    {
        return sectionElements[section].Count;
    }

    public override void RowSelected (UITableView tableView, NSIndexPath indexPath)
    {
        Element display = sectionElements[indexPath.Section][indexPath.Row];
        app.ShowAlert ("RowSelected", "You selected " + display.Name);
    }

    public override UITableViewCell GetCell (UITableView tableView, NSIndexPath indexPath)
    {
        UITableViewCell cell = tableView.DequeueReusableCell ("mycell");
        if (cell == null)
        {
            cell = new UITableViewCell (UITableViewCellStyle.Value2, "mycell");
        }

        Element display = sectionElements[indexPath.Section][indexPath.Row];
        cell.TextLabel.Text = display.Symbol;
        cell.DetailTextLabel.Text = display.Name;

        return cell;
    }
}
```
```