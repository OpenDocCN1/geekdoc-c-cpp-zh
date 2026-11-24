![](bbox=[0.156, 0.083, 0.832, 0.386])

Notice that the second element is visually above the first. This is often referred to as “Z order” because in a three-dimensional coordinate space, an imaginary Z axis comes out of the screen. In Chapter 4 you’ll see a way to override this behavior.

Of course, overriding is not a generalized solution to displaying multiple items of text! In Chapter 5 you’ll see how to define rows and columns in the Grid for layout purposes, but another approach to organizing multiple elements in a single-cell Grid is to use various values of HorizontalAlignment and VerticalAlignment to prevent them from overlapping. The InternationalHelloWorld program displays “hello, world” in nine different languages. (Thank you, Google Translate!)

```
Project: InternationalHelloWorld / File: BlankPage.xaml (excerpt)
<Page
  x:Class="InternationalHelloWorld.BlankPage"
  ...
  FontSize="40">
  <Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <!-- Chinese (simplified) -->
    <TextBlock Text="你好，世界"
      HorizontalAlignment="Left"
      VerticalAlignment="Top" />
    <!-- Urdu -->
    <TextBlock Text="السلام علیکم"
      HorizontalAlignment="Center"
      VerticalAlignment="Top" />
    <!-- Japanese -->
    <TextBlock Text="こんにちは、世界中のみなさん"
      HorizontalAlignment="Right"
      VerticalAlignment="Top" />
```