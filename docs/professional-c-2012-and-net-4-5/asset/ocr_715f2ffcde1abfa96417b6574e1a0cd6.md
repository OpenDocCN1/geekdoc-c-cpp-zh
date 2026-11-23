only the ItemsSource property of the DataGrid needs to be assigned. By default, the DataGrid creates columns based on the properties of the bound data (XAML file FormulaDemo/GridUC.xaml):

```
<UserControl x:Class="FormulaDemo.GridUC"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation*"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006*"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="300*">
    <Grid>
        <DataGrid.RowDefinitions>
            <RepeatButton Margin="5* Click=">OnPrevious*>Previous</RepeatButton>
            <RepeatButton Margin="5* Click=">OnNext*>Next</RepeatButton>
        </Grid.RowDefinitions>
        <StackPanel Orientation="Horizontal" Grid.Row="0*>
            <Button Click=">OnPrevious*>Previous</Button>
            <Button Click=">OnNext*>Next</Button>
        </StackPanel>
        <DataGrid Grid.Row="1* ItemsSource="{Binding}" />
    </Grid>
</UserControl>
```

The code-behind uses the same Formula database as the previous TreeView example. The DataContext of the UserControl is set to the Races property. This property returns IEnumerable<object>. Instead of assigning a strongly typed enumeration, an object is used to make it possible to create an anonymous class with the LINQ query. The LINQ query creates an anonymous class with Year, Country, Position, Racer, and Car properties and uses a component to access races and RaceResults. It also accesses other anonymous classes in the query, and it uses the Skip and Take methods to implement paging functionality is implemented. The size of a page is fixed to 50 items, and the current page changes with the OnNext and OnPrevious handlers (code file FormulaDemo/GridUC.xaml.cs):

```
using System.Collections.Generic;
using System.Linq;
using System.Windows;
using System.Windows.Controls;

namespace FormulaDemo
{
    public partial class GridUC : UserControl
    {
        private int currentPage = 0;
        private int pageSize = 50;
        private FormulaEntities data = new FormulaEntities();
        public GridUC()
        {
            InitializeComponent();
            this.DataContext = Races;
        }

        public IEnumerable<object> Races
        {
            get
            {
                return (from r in data.Races
                    from rr in r.RaceResults
                    orderby r.Date ascending
                    select new
                    {
                        r.Date.Year,
                        r.Circuit.Country,
                        rr.Position,
```