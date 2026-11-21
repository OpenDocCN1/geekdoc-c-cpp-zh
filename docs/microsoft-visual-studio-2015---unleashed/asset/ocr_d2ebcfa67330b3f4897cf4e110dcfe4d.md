```
mc:Ignorable="d">
<Grid Background="{StaticResource ApplicationPageBackgroundThemeBrush}">
<Grid.RowDefinitions>
<RowDefinition Height="140" />
<RowDefinition Height="*" />
</Grid.RowDefinitions>
<TextBlock x:Name="pageTitle" Grid.Row="0" IsHitTestVisible="false" Style="{StaticResource PageHeaderTextStyle}" Text="{StaticResource AppName}" Margin="50,0,0,50"/>
<GridView x:Name="ImagesGridView" Grid.Row="1" HorizontalAlignment="Left" VerticalAlignment="Top" SelectionMod Padding="120,126,120,50" SelectionChanged="ImagesGridView_Sel" ItemsSource="{Binding Images}">
<GridView.ItemContainerStyle>
<Style TargetType="GridViewItem">
<Setter Property="HorizontalContentAlignment" Value="Stretch"/>
<Setter Property="VerticalContentAlignment" Value="Top"/>
<Setter Property="HorizontalAlignment" Value="Stretch"/>
<Setter Property="VerticalAlignment" Value="Top"/>
</Style>
</GridView.ItemContainerStyle>
<GridView.ItemTemplate>
<DataTemplate>
<Grid HorizontalAlignment="Stretch">
<Grid.RowDefinitions>
<RowDefinition Height="175"/>
</Grid.RowDefinitions>
<Image Grid.Row="0" Height="175" Width="275" Source="{Binding Image}" Stretch="UniformToFill"/>
</Grid>
</DataTemplate>
</GridView.ItemTemplate>
</GridView>
</Grid>
```