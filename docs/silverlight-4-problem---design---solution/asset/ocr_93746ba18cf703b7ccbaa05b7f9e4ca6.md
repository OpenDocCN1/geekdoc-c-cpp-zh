```
TargetType="data_primitives:DataGridColumnHeader">
    <Grid Name="Root">
    <Grid.RowDefinitions>
    <RowDefinition Height="**" />
    <RowDefinition Height="**" />
    <RowDefinition Height="**" />
    <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
    <ColumnDefinition Width="Auto" />
    <ColumnDefinition Width="**" />
    <ColumnDefinition Width="Auto" />
    </Grid.ColumnDefinitions>
    <Rectangle x:Name="Background"
    Stretch="Fill" Fill="#FF1F3B5D" Grid.RowSpan="2" Grid.RowSpan="2" />
    Stretch="Fill" Grid.ColumnSpan="2" Grid.RowSpan="2" Grid.RowSpan="2" />
    Stretch="Fill" Grid.ColumnSpan="2" Grid.RowSpan="2" Grid.RowSpan="2" />
    <Rectangle.Fill>
    <LinearGradientBrush
    StartPoint=".7,0" EndPoint=".7,1">
    <GradientStop Color="#FFFFFFFF"
    Offset=".015" />
    <GradientStop Color="#FF9FFFFFF"
    Offset=".375" />
    <GradientStop Color="#BE5FFFFFF"
    Offset=".6" />
    <GradientStop Color="#C6FFFFFF"
    Offset="1" />
    </LinearGradientBrush>
    </Rectangle.Fill>
    </Rectangle>
    <CheckBox x:Name="CheckAll" Grid.RowSpan="3"
    Style="{StaticResource DataGridCheckBox}"
    Checked="CheckAll_Checked" Unchecked="CheckAll_Checked" />
    <Rectangle Name="VerticalSeparator"
    Grid.RowSpan="2" Grid.Column="2" Width="1" VerticalAlignment="Stretch"
    Fill="{TemplateBinding SeparatorBrush}" Visibility="{TemplateBinding
    SeparatorVisibility}" />
    </Grid>
    </ControlTemplate>
    </Setter.Value>
    </Setter>
    </Style>
    <Style x:Key="DeleteSelectedStyle" TargetType="Button">
    <Setter Property="Content" Value="Delete Selected" />
    <Setter Property="HorizontalAlignment" Value="Right" />
    <Setter Property="Margin" Value="0,10,0,0" />
    </Style>
    <data:DataGrid x:Name="FoodLogGrid" Style="{StaticResource DataGrid}"
    <data:DataGrid.Columns>
    <data:DataGridTemplateColumn Header="Foods" HeaderStyle="{StaticResource
    DataGridColumnHeaderCentered)">
```