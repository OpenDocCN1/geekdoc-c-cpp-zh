```
Checked="OnEndLineCapRadioButtonChecked">
    <RadioButton Tag="
        <PenLineCap.Triangle></PenLineCap>
    </RadioButton.Tag>
</RadioButton>
</StackPanel>
```

```
<StackPanel Name="lineJoinPanel"
            Grid.Row="1" Grid.Column="1"
            HorizontalAlignment="Center"
            Margin="24">
    <RadioButton Content="Bevel join"
                 Checked="OnLineJoinRadioButtonChecked"
                 Tag="PenLineJoin.Bevel"/>
    <RadioButton.Tag>
        <PenLineJoin.Bevel></PenLineJoin>
    </RadioButton.Tag>
</RadioButton>
    <RadioButton Content="Miter join"
                 Checked="OnLineJoinRadioButtonChecked"
                 Tag="PenLineJoin.Miter"/>
    <RadioButton.Tag>
        <PenLineJoin.Miter></PenLineJoin>
    </RadioButton.Tag>
</RadioButton>
    <RadioButton Content="Round join"
                 Checked="OnLineJoinRadioButtonChecked"
                 Tag="PenLineJoin.Round"/>
    <RadioButton.Tag>
        <PenLineJoin.Round></PenLineJoin>
    </RadioButton.Tag>
</RadioButton>
</StackPanel>
```

```
<Polyline Name="polyline"
          Grid.Row="0"
          Grid.Column="1"
          Points="0 0, 500 0, 1000 0"
          Stroke="{StaticResource ApplicationTextBrush}"
          StrokeThickness="100"
          Stretch="Fill"
          Margin="24" />
</Grid>
```

Each of the three groups of RadioButton controls is in its own StackPanel, and all the controls within each StackPanel share the same handler for the Checked event.

The markup doesn't put any RadioButton in its checked state. This is the responsibility of the constructor in the code-behind file. At the bottom of the markup is a thick Polyline waiting for its StrokeStartLineCap, StrokeEndLineCap, and StrokeLineJoin properties to be set. This happens in the three Checked event handlers also in the code-behind file: