files. These have names such as tomxx.jpg, where xx is the original page number of the book where that illustration appeared. From within the Visual Studio project, I then added all 28 of these JPEG files to the Images folder.

Most of the rest of the work involved the BlankPage.xaml file. Each paragraph of the book became a TextBlock, and these I interspersed with Image elements referencing the JPEG files in the Images folder.

However, I felt it necessary to deviate somewhat from the ordering of the text and images in Project Gutenberg's HTML file. A PDF of the original edition of The Tale of Tom Kitten on the Internet Archive site (http://archive.org/details/taleoftomkitten00pottuoft) reveals how Miss Potter's illustrations are associated with the text of the book. There are two patterns:

+   1. Text appears on the verso (left-hand, even-numbered) page with an accompanying illustration on the recto (right-hand, odd-numbered) page.
+   
+   2. Text appears on the recto page with an accompanying illustration on the verso page.

Adapting this paginated book to a continuous format required altering the order of the text and image in this second book so that the text appears before the accompanying illustration. That's why you'll see some page swaps in the XAML file.

Given the very many TextBlock and Image elements, styles seemed almost mandatory:

Project: TheTaleOfTomKitten | File: BlankPage.xaml (excerpt)

```
<Page.Resources>
<Style x:Key="commonTextStyle" TargetType="TextBlock">
    <Setter Property="FontFamily" Value="Century Schoolbook" />
    <Setter Property="FontSize" Value="36" />
    <Setter Property="Foreground" Value="Black" />
    <Setter Property="Margin" Value="0 12" />
</Style>
<Style x:Key="paragraphTextStyle" TargetType="TextBlock"
       BasedOn="{StaticResource commonTextStyle}">
    <Setter Property="TextWrapping" Value="Wrap" />
</Style>
<Style x:Key="frontMatterTextStyle" TargetType="TextBlock"
       BasedOn="{StaticResource commonTextStyle}">
    <Setter Property="TextAlignment" Value="Center" />
</Style>
<Style x:Key="imageStyle" TargetType="Image">
    <Setter Property="Stretch" Value="None" />
    <Setter Property="HorizontalAlignment" Value="Center" />
</Style>
</Page.Resources>
```

Notice the Margin value that provides a little spacing between the paragraphs. Each TextBlock element references either paragraphTextStyle (for the actual paragraphs of the book) or frontMatterTextStyle (for all the titles and other information that appears in the front of the book). I