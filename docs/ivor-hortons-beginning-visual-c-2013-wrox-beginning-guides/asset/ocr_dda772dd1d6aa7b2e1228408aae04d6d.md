# Initialize the MainPage Object

All the basic initialization for the game will be done in the MainPage class constructor. The default implementation includes a call to the InitializeComponent() function that sets up the UI components. Be sure to put any code that references UI component objects after this function call. You can amend the constructor definition to the following:

```
MainPage::MainPage()
{
    InitializeComponent();

    // cardCount is number of rows x number of columns in cardGrid
    cardCount =
        cardGrid->ColumnDefinitions->Size*cardGrid->RowDefinitions->Size;

    // Initialize type names for card elements
    typeCircle = Ellipse::typeid->FullName;
    typeSquare = Rectangle::typeid->FullName;
    typeTriangle = Polygon::typeid->FullName;

    // Create arrays to store element handles for the cards
    // Each type is in a separate array and will be stored in card sequence
    circles = ref new Array<Ellipse^>(cardCount);
    triangles = ref new Array<Polygon^>(cardCount);
    squares = ref new Array<Rectangle^>(cardCount);
    ellipses = ref new Array<Ellipse^>(cardCount);

    grids = ref new Array<Grid^>(cardCount);

    InitializeCardPack();
    SetUpUIState();
    InitializeGame();
}
```

You initialize cardCount to the number of cells in cardGrid, as the product of the numbers of rows and columns. Next, you initialize the members that store the type names for the shapes. The expression Ellipse::typeid results in a handle of type Platform::Type that identifies the Ellipse type. The FullName property value for a Type object is a handle to a String object containing the type name. Every WinRT object inherits the GetType() function from the Object base class, which returns a handle to the Type object for the object. Thus you obtain the actual type name for a shape object referenced through a Shape^ handle by calling its inherited GetType() member and accessing the FullName property value of the object that it returns.

The arrays that hold the handles for the Grid objects in cardGrid and the child elements of the Grid objects have cardCount elements. After the basic data initialization in the constructor, you call the three new member functions to initialize the card pack, set up the states of the UI elements, and initialize the game with a shuffled card pack.

To use the shape type names without qualifying them with the namespace name, you need to add the following using directive to MainPage.xaml.cpp:

```
using namespace Windows::UI::Xaml::Shapes;
```