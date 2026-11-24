could have made the style for the `Image` element an implicit style by simply removing the `x:Key` attribute of removing the `Style` attributes from the `Image` elements.

Many of the `TextBlock` elements that comprise the front matter have various local `FontSize` settings. Books generally are printed with black ink on white pages, so I hard-coded the `Foreground` of the `TextBlock` to black and set the `Background` of the `Grid` to white. To restrict the text to reasonable line lengths, the `StackPanel` is given a `MaxWidth` of 640 and centered within the `ScrollViewer`. Here's a little excerpt of the alternating `TextBlock` elements and `Image` elements:

```
Project: TheTaleOfTomKitten | File: BlankPage.xaml (excerpt)
<Grid Background="White">
    <ScrollViewer>
        <StackPanel MaxWidth="640"
                    HorizontalAlignment="Center">
            ...
            <-- pg. 38 -->
            <TextBlock Style="{StaticResource paragraphTextStyle}">
                &#xf023;&#xf023;Mittens laughed so that she fell off the
                wall. Moppet and Tom descended after her; the pinafores
                and all the rest of Tom's clothes came off on the way down.
            </TextBlock>
            ...
            <TextBlock Style="{StaticResource paragraphTextStyle}">
                &#xf023;&#xf023;&#xf023;"Come! Mr. Drake Puddle-Duck," said Moppet
                -- "Come and help us to dress him! Come and button up Tom!"
            </TextBlock>
            <Image Source="Images/tom39.jpg" Style="{StaticResource imageStyle}" />
            <-- pg. 41 -->
            <TextBlock Style="{StaticResource paragraphTextStyle}">
                &#xf023;&#xf023;&#xf023;Mr. Drake Puddle-Duck advanced in a slow
                sideways manner, and picked up the various articles.
            </TextBlock>
            <Image Source="Images/tom40.jpg" Style="{StaticResource imageStyle}" />
            ...
        </StackPanel>
    </ScrollViewer>
</Grid>
```

The two &#xf023; characters at the beginning of each paragraph are em-spaces. These provide a first-line indentation, which, unfortunately, is something not provided by the `TextBlock` property.

You can read this book in either landscape or portrait mode: