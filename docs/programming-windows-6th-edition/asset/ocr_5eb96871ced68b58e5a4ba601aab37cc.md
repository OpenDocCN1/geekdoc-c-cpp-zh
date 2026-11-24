![](bbox=[0.12, 0.08, 0.8, 0.36])

The StackPanel is now occupying the entire page, and each of the individual elements is occupying the full height of the StackPanel. TextBlock aligns itself at the top, and the other elements are in the center. Setting the HorizontalAlignment and VerticalAlignment settings of the Panel to Center tightens up the space the panel occupies and moves it to the center of the display, like this:

![](bbox=[0.12, 0.5, 0.8, 0.79])

The height of the StackPanel is now governed by the height of its tallest element, but all the elements are stretched to that height. To center all the elements relative to each other, the easiest approach is to give them all VerticalAlignment settings of Center.