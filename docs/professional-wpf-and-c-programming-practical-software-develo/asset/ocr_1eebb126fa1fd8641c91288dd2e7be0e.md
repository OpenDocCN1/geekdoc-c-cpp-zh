```
FixedDocument fixedDocument = new FixedDocument ();
// Configure FixedDocument object for printing
fixedDocument.DocumentPaginator.PageSize
= new Size (900, 1200);
string content = GetTextContent (fileName);

PageContent pageContent = new PageContent ();
FixedPage fixedPage = new FixedPage ();
TextBlock textBlock = new TextBlock ();
fixedPage.Width =
fixedDocument.DocumentPaginator.PageSize.Width - 50;
fixedPage.Height =
fixedDocument.DocumentPaginator.PageSize.Height;

textBlock.TextWrapping = TextWrapping.Wrap;
textBlock.Width = fixedPage.Width - 100;

textBlock.Margin = new Thickness (50);

textBlock.Text = content;
fixedPage.Children.Add (textBlock);
((System.Windows.Markup.IAddChild)pageContent).
AddChild (fixedPage);
fixedDocument.Pages.Add (pageContent);
documentViewer.Document = fixedDocument;
}
```

The program output is also shown below.