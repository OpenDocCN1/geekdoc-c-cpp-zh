The received observableCollection<MenuEntry> is assigned to the menus variable that is used to build up the fixed page:

```
internal void NavigationService_LoadCompleted(object sender,
    NavigationEventArgs e)
{
    menus = e.ExtraData as ObservableCollection<MenuEntry>;
    fixedDocument = new FixedDocument();
    var pageContent1 = new PageContent();
    FixedDocument.Pages.Add(pageContent1);
    FixedDocument.Pages.Add(pageContent1);
    pageContent1.Child = GetHeaderContent();
    pageContent1.Child = GetLogoContent();
    pageContent1.Children.Add(GetHeaderContent());
    pageContent1.Children.Add(GetLogoContent());
    pageContent1.Children.Add(GetDateContent());
    pageContent1.Children.Add(GetMenuContent());
    viewer.Document = fixedDocument;
}
NavigationService.LoadCompleted -= NavigationService_LoadCompleted;
```

code snippet CreateXps/DocumentPage.xaml.cs

Fixed documents are created with the FixedDocument class. The FixedDocument class only contains PageContent elements that are accessible via the Pages property. The PageContent elements must be added to the document in the order they should appear on the page. PageContent defines the content of a single page.

PageContent has a Child property such as a FixedPage can be associated with it. To the FixedPage you can add elements of type UIElement to the Children collection. This is where you can add all the elements you've learned about in the last two chapters, including a TextBlock element that itself can contain Inline and Block elements.

In the sample code, the children to the FixedPage are created with helper methods GetHeaderContent(), GetLogoContent(), GetDateContent(), and GetMenuContent()...

The method GetHeaderContent() creates a TextBlock that is returned. The TextBlock has the Inline element Bold added, which in turn has the Run element added. The Run element then contains the header text for the document. With FixedPage.SetLeft() and FixedPage.SetTop() the position of the TextBox within the fixed page is defined:

```
private UIElement GetHeaderContent()
{
    var txt1 = new TextBlock();
    text.FontFamily = new FontFamily("Mangal");
    text1.FontSize = 34;
    text1.HorizontalAlignment = HorizontalAlignment.Center;
    Canvas.SetLeft(text1, Bold new Run("cn elements"));
    FixedPage.SetLeft(txt1, 170);
    FixedPage.SetTop(txt1, 40);
    return text1;
}
```

The method GetLogoContent() adds a logo in the form of an Ellipse with a RadialGradientBrush to the fixed document:

```
private UIElement GetLogoContent()
{
    var ellipse = new Ellipse
    Width = 90,
```