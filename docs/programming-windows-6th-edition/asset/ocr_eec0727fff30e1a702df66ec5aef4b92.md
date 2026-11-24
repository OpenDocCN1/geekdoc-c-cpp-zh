```
};
TextBlock txtblkName = new TextBlock
{
    Text = property.Name,
    FontSize = 24
};
vertStackPanel1.Children.Add(txtblkName);

TextBlock txtblkRgb = new TextBlock
{
    Text = String.Format("{0:X2}-{1:X2}-{2:X2}-{3:X2}",
                         clr.A, clr.R, clr.G, clr.B),
    FontSize = 18
};
vertStackPanel1.Children.Add(txtblkRgb);

StackPanel horzStackPanel = new StackPanel
{
    Orientation = Orientation.Horizontal
};

Rectangle rectangle = new Rectangle
{
    Width = 72,
    Height = 72,
    Fill = new SolidColorBrush(clr),
    Margin = new Thickness(6)
};

horzStackPanel1.Children.Add(rectangle);
horzStackPanel1.Children.Add(vertStackPanel1);
stackPanel1.Children.Add(horzStackPanel);
}
}
```

Now, there's nothing really wrong with this code, except that there are numerous ways to do it better, and by “better” I don’t mean faster or more efficient but cleaner and more elegant—and most importantly—easier to maintain and modify.

Let’s look at a better solution, but at the same time be aware that I won’t be finished with this example until a future chapter, where you’ll see not only a better way of doing it, but the best way of doing it.

The key to making this program better is expressing those color items—the nested StackPanel and TextBlock and Rectangle—in XAML. Just offhand, this doesn’t seem possible. We can’t put this XAML in the BlankPage.xaml file because we can’t tell XAML to make 141 instances of the item unless we actually paste in 141 copies, and I suspect we’re all agreed that would be the worst way to do it.

The ColorList2 program shows how to do it. After creating the project, I right-clicked the project name in the Solution Explorer and selected Add and New Item. In the Add New Item dialog box, I chose User Control and gave it a name of ColorItem.xaml. This process creates a pair of files: