```
<MenuItem Header="_Help">
    <MenuItem Header="_About MiddleShire Bell Ringers" Name="about" >
        <MenuItem.Icon>
            <Image Source="Ring.bmp"/>
        </MenuItem.Icon>
    </MenuItem>
</Menu>
</Menu>
```

18. The final tweak is to ensure that the text for the menu items is styled in a consistent manner with the rest of the form. In the XAML pane, edit the definition of the top-level menu1 element and set the Style property to the BellRingersFontStyle style, as shown in bold type here:

```
<Style Style="{StaticResource bellRingersFontStyle}" ... Name="menu1" ... >
```

Note that the child menu items automatically inherit the style from the top-level menu item that contains them.

19. On the Debug menu, click Start Without Debugging to build and run the application again.

When the form appears, click the File menu. You should now see that the text of the menu items is displayed in the correct font and that the icons appear with the child menu items, like this:

![](bbox=[0.23, 0.495, 0.74, 0.605])

20. Close the form, and return to Visual Studio 2010.

# Types of Menu Items

You have been using the MenuItem element to add child menu items to a Menu control. You have seen that you can specify the items in the top-level menu as MenuItem elements and then add nested MenuItem elements to define your menu structure. The nested MenuItem elements can themselves contain further nested MenuItem elements if you want to create cascading menus. In theory, you can continue this process to a very deep level, but in practice you should probably not go beyond two levels of nesting.