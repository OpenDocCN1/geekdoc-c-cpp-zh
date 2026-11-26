```
```
</StackPanel>
    </Border>
    <Border x:Name="LinksBorder" Style="{StaticResource
LinksBorderStyle}">
        <StackPanel x:Name="LinksStackPanel",
Style="{StaticResource LinksStackPanelStyle}">
            <HyperlinkButton x:Name="Link1",
Style="{StaticResource LinkStyle}" NavigateUri="/Home"
TargetName="ContentFrame" Content="home" />
            <Rectangle x:Name="Divider1" Style="{StaticResource
DividerStyle}" />
            <HyperlinkButton x:Name="Link2",
Style="{StaticResource LinkStyle}" NavigateUri="/About"
TargetName="ContentFrame" Content="about" />
        </StackPanel>
    </Border>
</Grid>
</UserControl>
```
```

As you can see, there are two possible links to click, one for viewing the about page, and another for viewing the home page. Running the project at this point will display both the about and home page titles in the browser, as shown in Figures 4-2 and 4-3.

![](bbox=[0.14, 0.47, 0.86, 0.86])

FIGURE 4-2