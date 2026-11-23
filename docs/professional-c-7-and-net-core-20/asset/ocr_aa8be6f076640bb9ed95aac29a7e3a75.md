```
SelectionChanged="{x:Bind ViewModel.OnNavigationSelectionChanged,
    Mode=OneWay}">
    <NavigationView.MenuItems>
        <NavigationViewItem Content="Books" Tag="books">
            <NavigationViewItem.Icon>
                <FontIcon FontFamily="Segoe MDL2 Assets" Glyph="&#xE8FD;" />
            </NavigationViewItem.Icon>
        </NavigationViewItem>
    </NavigationView.MenuItems>
    <Frame x:Name="ContentFrame" Margin="24">
        <Frame.ContentTransitions>
            <TransitionCollection>
                <NavigationThemeTransition/>
            </TransitionCollection>
        </Frame.ContentTransitions>
    </Frame>
</NavigationView>
```

> NOTE The NavigationView control is discussed in Chapter 33.

Figure 34-8 shows the NavigationView of the running app with the navigation item to the BooksPage.

![](bbox=[0.1, 0.43, 0.88, 0.65])

# FIGURE 34-8

The BooksPage contains a ListView and binds the ItemsSource to the ItemsViewModel property of the BooksViewModel. Usually you would bind it to the Items property of the BooksViewModel. However, the display of a single list item is not only used to show the value of the Book objects, but also contains buttons that are bound to commands. To implement such functionality, another view model is used for the items. How this can be done is discussed in the section “Using Actions in List Items” (code file BooksApp/Views/BooksPage.xaml):

```
<StackPanel Orientation="Horizontal" Grid.Row="1*">
    <AppBarButton Icon="Refresh" IsCompact="True">
        <Command="{x:Bind ViewModel.RefreshCommand}"
    </AppBarButton>
    <AppBarButton Icon="Add" IsCompact="True"
        Command="{x:Bind ViewModel.AddCommand}">
        <Label="Add Book" />
    </AppBarButton>
</StackPanel>
```