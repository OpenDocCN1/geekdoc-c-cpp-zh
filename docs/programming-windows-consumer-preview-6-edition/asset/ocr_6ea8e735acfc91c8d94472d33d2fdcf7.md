```
</Grid>
```

The TextBlock is clipped to the dimensions of the Grid. You could make the Grid larger of course, but you might be stuck with this Grid size, perhaps because of other child elements. Still, you want the TextBlock to be aligned with these other elements without being clipped to the Grid.

The extremely simple solution is to put a Canvas in the Grid and put the TextBlock in that Canvas:

```
<Grid Width="200" Height="100">
    <Canvas>
        <TextBlock Text="Text in a Small Grid" FontSize="144" />
    </Canvas>
</Grid>
```

Even though the Canvas is now clipped to the size of the Grid, the TextBlock is not. The TextBlock is still where you want it—aligned with the upper-left corner of the Grid—but it's now displayed without any clipping.

It's a very simple technique that can be very useful when you need it.