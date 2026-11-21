```
```xml
<Window x:Class="AdventureWorksWPF.MainWindow"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
Title="MainWindow" Height="350" Width="525"
xmlns:my="Clr-namespace:AdventureWorksWPF"
Loaded="Window_Loaded">
<Window.Resources>
<my:AdventureWorksPurchasingDataSet
x:Key="adventureWorksPurchasingDataSet" />
<CollectionViewSource x:Key="purchaseOrderHeaderViewSource"
Source="{Binding Path=PurchaseOrderHeader,
Source={StaticResource adventureWorksPurchasingDataSet}}" />
</Window.Resources>
<Grid DataContext="{StaticResource purchaseOrderHeaderViewSource}">
<Grid.ColumnDefinitions>
<ColumnDefinition Width="150" />
<ColumnDefinition Width="*" />
</Grid.ColumnDefinitions>
<ListBox Grid.Column="0" Margin="5"
x:Name="listBoxPurchaseOrders"
VerticalAlignment="Stretch"
DisplayMemberPath="PurchaseOrderID" ItemsSource="{Binding}"
/>
</Grid>
</Window>
```
```