appropriate shape type. The child elements that are TextBlock handles are stored in the cardBacks array. The elements in the arrays that store handles to shapes, card backs, and grids need to be in the same order as their occurrence in cardGrid. Here's the code:

```
```csharp
void MainPage::SetOUIState()
{
    // Handle the collection of grids in cardGrid
    auto elements = cardGrid->Children;

    size_t index {};    // Index to shape arrays
    size_t rowLength(cardGrid->ColumnDefinitions->Size)); // Length of a grid row

    // Iterate over the child elements to cardGrid and store
    // the Grid^ handles in the grids array in sequence
    for (UIElement^ element : elements)
    {
        String^ elementType = element->GetType()->FullName;   // Get element type
        if (Grid::typeid->FullName == elementType)    // Make sure it's a grid
        {
            auto grid = safe_cast<Grid^>(element);
            auto row = cardGrid->GetRow(grid);    // Get the grid row
            auto column = cardGrid->GetColumn(grid);    // and column location.
            index = row * rowLength + column;    // Save row/column
            grids[index] = grid;    // Save the grid

            // A grid in each cell contains another grid as child.
            // We know that's always the case so get the child grid:
            grid = safe_cast<Grid^>(grid->Children->GetAt(0));

            auto shapes = grid->Children;    // Get the child shapes
            // Iterate over the child elements to the current Grid and store
            // the shape element handles in the array for their type in sequence
            for (UIElement^ element : shapes)
            {
                elementType = element->GetType()->FullName;   // Get element type

                // Store a circle in circles array & do the same for the other elements
                // Only card backs will be visible - all other shapes collapsed.
                if (typeCircle == elementType)
                {
                    circles[index] = safe_cast<Ellipse^>(element);
                    element->Visibility = Windows::UI::Xaml::Visibility::Collapsed;
                }
                else if (typeSquare == elementType)
                {
                    squares[index] = safe_cast<Rectangle^>(element);
                    element->Visibility = Windows::UI::Xaml::Visibility::Collapsed;
                }
                else if (typeTriangle == elementType)
                {
                    triangles[index] = safe_cast<Polygon^>(element);
                    element->Visibility = Windows::UI::Xaml::Visibility::Collapsed;
                }
                else if (TextBlock::typeid->FullName == elementType)
                {
```
```