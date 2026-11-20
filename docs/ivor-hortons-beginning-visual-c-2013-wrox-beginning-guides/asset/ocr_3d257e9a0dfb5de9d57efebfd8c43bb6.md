```
Platform::Array<Windows::UI::Xaml::Shapes::Rectangle^>^ squares;
Platform::Array<Windows::UI::Xaml::Shapes::Polygon^>^ triangles;
Platform::Array<Windows::UI::Xaml::Controls::TextBlock^>^ cardBacks;
```

These arrays will each have cardCount elements.

You will also need an array of Card objects:

```
Platform::Array<Card^>^ cardPack; // The pack of cards
```

You'll need an #include directive for Card.h in MainPage.xaml.h. You can create the cardPack array in the MainPage constructor with cardCount elements, each storing a handle to a Card object. You'll be shuffling the handles in this array for each new game because it is the deck of cards for the game.

You can add members that are handles to String objects that will store the type names for the child elements in cardGrid:

```
// Type names for card elements
Platform::String^ typeCircle;
Platform::String^ typeSquare;
Platform::String^ typeTriangle;
```

These also must be initialized in the MainPage constructor. You will be able to determine the precise type name for an object referenced by a Shape^ handle by comparing it to these members. You'll need more data members when you implement the event handlers, but that will suffice for now.

# Adding Member Functions

You can add the three member functions identified earlier:

```
private:
// Game functions
void InitializeCardPack(); // Initialize cardPack to two of each card
void SetUpUIState(); // Initialize the child elements of cardGrid
void InitializeGame(); // Set up a game with a shuffled cardPack
```

If you put empty definitions for these functions in MainPage.xaml.cpp, the application will be compilable:

```
// Initialize the pack of cards so it contains 12 different pairs
void MainPage::InitializeCardPack()
{
// Code to be added here...
}
```

```
// Set up the initial UI state and stores elements in grid cell order
void MainPage::SetUpUIState()
{
// Code to be added here...
}
```

```
// Shuffle the cards and deal
void MainPage::InitializeGame()
{
// Code to be added here...
}
```

The basic initialization for the game will be done in the MainPage constructor, so let's look at that next.