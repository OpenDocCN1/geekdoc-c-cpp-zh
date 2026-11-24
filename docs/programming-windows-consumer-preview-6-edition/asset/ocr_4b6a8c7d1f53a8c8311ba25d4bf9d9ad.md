```
<RadioButton Content="Flat start"
             Checked="OnStartLineCapRadioButtonChecked">
    <RadioButton.Tag>
        <PenLineCap>Flat</PenLineCap>
    </RadioButton.Tag>
</RadioButton>
<RadioButton Content="Round start"
             Checked="OnStartLineCapRadioButtonChecked">
    <RadioButton.Tag>
        <PenLineCap>Round</PenLineCap>
    </RadioButton.Tag>
</RadioButton>
<RadioButton Content="Square start"
             Checked="OnStartLineCapRadioButtonChecked">
    <RadioButton.Tag>
        <PenLineCap>Square</PenLineCap>
    </RadioButton.Tag>
</RadioButton>
<RadioButton Content="Triangle start"
             Checked="OnStartLineCapRadioButtonChecked">
    <RadioButton.Tag>
        <PenLineCap>Triangle</PenLineCap>
    </RadioButton.Tag>
</RadioButton>
</StackPanel>

<StackPanel Name="endLineCapPanel"
            Grid.Row="0" Grid.Column="2"
            Margin="24">
    <RadioButton Content="Flat end"
                 Checked="OnEndLineCapRadioButtonChecked">
        <RadioButton.Tag>
            <PenLineCap>Flat</PenLineCap>
        </RadioButton.Tag>
    </RadioButton>
    <RadioButton Content="Round end"
                 Checked="OnEndLineCapRadioButtonChecked">
        <RadioButton.Tag>
            <PenLineCap>Round</PenLineCap>
        </RadioButton.Tag>
    </RadioButton>
    <RadioButton Content="Square end"
                 Checked="OnEndLineCapRadioButtonChecked">
        <RadioButton.Tag>
            <PenLineCap>Square</PenLineCap>
    </RadioButton.Tag>
</RadioButton>
<RadioButton Content="Triangle End"
```