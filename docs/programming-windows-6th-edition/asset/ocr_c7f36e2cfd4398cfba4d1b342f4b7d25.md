the left column of the Reference Manager, select Browse, and then click the Browse button in the lower right corner. This will allow you to browse to the directory location where the Petzold.Windows8.Controls.dll file is located (which is the bin/Debug directory of the Petzold.Windows8.Controls project in the ColorList3 solution), and you can select that DLL.

The disadvantage to this method is that you're assuming that the library is complete and finished and that you won't need to make any changes. You're referencing a DLL rather than the project with its source code. However, in my experience the really big disadvantage to this method is that it doesn't work quite right with the current release of Windows 8 when there are XAML files involved.

That leaves us with:

Method 3: In the ColorWrap solution, right-click the solution name and select Add and Existing Project. The existing project you want to add is the library. In the Add Existing Project dialog box, navigate to the Petzold.Windows8.Controls.csproj file. This is the C# project file maintained by Visual Studio in the ColorList3 solution. Select that project. The project is not copied! Instead, only a reference is created to that library project. Regardless, Visual Studio can still determine if the library needs to be rebuilt, and it performs that rebuild if necessary.

Now the Petzold.Windows8.Controls project is part of the ColorWrap solution, but the ColorWrap application project still needs a reference to the library. Right-click the References section under the ColorWrap project and select the library from the solution, just as you did in ColorList3.

It could be that you have two instances of Visual Studio running, perhaps with the ColorList3 and ColorWrap solutions loaded, both of which let you make changes to the Petzold.Windows8.Controls library. That's generally OK as long as you save or compile after making changes. If the same file is open in both instances of Visual Studio and you make changes to that file, the other instance of Visual Studio will notify you of changes when that file is saved to disk.

With these preliminaries out of the way, the left's focus on the ColorWrap program, which demonstrates how to display these colors with a VariableSizedWrapGrid panel. Despite the name of this panel, it really wants all the items to be the same size, and that's why I added the explicit Width to the Border in ColorItem.

Like StackPanel, VariableSizedWrapGrid has an Orientation property and the default is Vertical. The first items in the Children collection are displayed in a column. The difference is that VariableSizedWrapGrid will use multiple columns, just like the Windows 8 start screen. This means that the default VariableSizedWrapGrid must be horizontally scrolled, so ScrollViewer properties must be set accordingly. Here's the XAML file:

Project: ColorWrap | File: BlankPage.xaml (excerpt)

```
<Grid Background="StaticResource ApplicationPageBackgroundBrush">
    <ScrollViewer HorizontalScrollBarVisibility="Visible"
        VerticalScrollBarVisibility="Disabled">
        <VariableSizedWrapGrid Name="wrapPanel" />
    </ScrollViewer>
</Grid>
```