
![](img/175d555d71dc6eb73bedfa229b3f8dfe_109_0.png)

Figure 3.4 - Shuffling a deck of cards and displaying the first 13 cards

To get Demo3c working, first, make Demo3c a subclass of Knight. Add the Shuffle member function to the Demo3c class, and override the Start, Update, DrawGUI, and EndGame functions. The code can be found in Demo3c.h here:

```cpp
#pragma once
#include "Knight.h"
class Demo3c : public Knight
{
public:
    void Start() override;
protected:
    void Update(float ElapsedSeconds) override;
    void DrawGUI() override;
    void EndGame() override;
private:
    void Shuffle();
};
```

We override the DrawGUI function because this demo renders 2D images without using a 3D camera, making DrawGUI ideal for handling the drawing task.

Before we delve deeper into the code implementation in Demo3.cpp, we need to define three arrays to store card information:

- CardIDs: Stores numbers from 0 to 51, representing the 52 cards
- CardImages: Holds the 52 loaded card images
- PickedCardIDs: Will contain the 13 picked cards' IDs after shuffling the deck

Here's the code:

```cpp
#define IMAGE_FILENAME_BUFFER_SIZE 64
#define DECK_CARD_COUNT 52
#define PICK_CARDS_COUNT 13
int CardIDs[DECK_CARD_COUNT];
Texture2D CardImages[DECK_CARD_COUNT];
int PickedCardIDs[PICK_CARDS_COUNT];
```

In the Start function, the primary task is to initialize the card IDs and load the card images. The CardIDs array is initialized with sequential numbers representing card indices, which will later be shuffled. The card images are then loaded into the CardImages array in the correct order. The LoadTexture function loads card images from the provided path:

```cpp
//Initialize card IDs and load card images
for (int i = 0; i < DECK_CARD_COUNT; ++i)
{
    //Initialize the card ID
    CardIDs[i] = i;
    if (i < PICK_CARDS_COUNT)
    {
        PickedCardIDs[i] = i;
    }
    //Load card image
    sprintf_s(imageFile, IMAGE_FILENAME_BUFFER_SIZE, ".././resources/textures/PokerDeckCards/%d.png", i);
    if (FileExists(imageFile))
    {
        CardImages[i] = LoadTexture(imageFile);
    }
}
```

At the end of the game, be sure to unload the card images. This can be done using the UnloadTexture function:

```cpp
void Demo3c::EndGame()
{
    for (int i = 0; i < DECK_CARD_COUNT; ++i)
    {
        UnloadTexture(CardImages[i]);
    }
    __super::EndGame();
}
```

The Shuffle function consists of a single line of code that calls the Shuffler class's member function, FisherYateShuffle, to shuffle the CardIDs array and output the picked card IDs:

```cpp
void Demo3c::Shuffle()
{
    Shuffler::FisherYateShuffle(CardIDs, DECK_CARD_COUNT,
                                PickedCardIDs, PICK_CARDS_COUNT);
}
```

In the DrawGUI function, use a loop to call DrawTexture and display the picked cards on the screen:

```cpp
int x = 15;
for (int i = 0; i < PICK_CARDS_COUNT; ++i)
{
    DrawTexture(CardImages[PickedCardIDs[i]], x, 180, WHITE);
    x += 120;
}
```

For full details of the source code, please refer to Demo3c.cpp in the GitHub repository.

With the shuffling process complete, the deck is now randomized and ready for use. Let's use a sorting method to arrange the cards in hand.

## Sorting algorithms

In game development, **sorting algorithms** play a crucial role in optimizing performance and enhancing gameplay, whether managing lists of game objects, prioritizing tasks, or organizing level data. Efficient sorting is the basic required optimization, which helps streamline efficient and responsive responses, such as smoother game experiences, faster loading times, and more effective data handling operations.

A well-sorted collection of data significantly enhances efficiency by enabling rapid data retrieval. It contributes to user-friendly list views, allowing for easy navigation and management of information. Additionally, sorting helps in prioritizing tasks effectively, ensuring that critical operations are handled promptly and improving overall system performance and user experience.

Several major sorting algorithms are commonly used in game development to efficiently manage and organize data:

- **QuickSort** is favored for its speed and efficiency in handling large datasets. It is not suitable for almost sorted datasets. The algorithm’s average complexity is _O(nlogn)_.
- **MergeSort** is known for its stability and predictable performance. The algorithm’s average complexity is _O(nlogn)_.
- **HeapSort** is useful for scenarios where a priority queue is needed. The algorithm’s average complexity is _O(nlogn)_.
- **InsertionSort** and **BubbleSort**, while less efficient for large datasets, can be handy for small or nearly sorted lists. The algorithm’s average complexity is _O(n²)_.

Sorting algorithms are widely covered in many courses and learning materials on data structures and algorithms, so we won’t explain them in detail here. However, we still mention them in this book because they are essential and frequently used in game development.

The C and C++ **Standard Libraries (STLs)** provide built-in Quicksort functions that are ready for use, though they differ slightly in naming. In the C STL, the function is called `std::qsort`, while in the C++ STL, it is `std::sort`.

### Demo3d: Sorting cards

Building on Demo3c, in Demo3d, we use the C STL function `std::qsort` to arrange the cards that were dealt in hand. It is easier for players to view their hands in an organized manner.

// Left Click: Shuffle the deck of cards.
Right Click: Sort the deck of cards.

### Shuffled cards

![](img/175d555d71dc6eb73bedfa229b3f8dfe_113_0.png)

// Left Click: Shuffle the deck of cards.
Right Click: Sort the deck of cards.

### Sorted cards

![](img/175d555d71dc6eb73bedfa229b3f8dfe_113_1.png)

Figure 3.5 – Sorting to organize shuffled cards

The difference between Demo3d and Demo3c is the addition of the SortDealtCards function in the Demo3d class, which organizes the cards in hand:

```cpp
void Demo3d::SortDealtCards()
{
    std::qsort(PickedCardIDs, PICK_CARDS_COUNT, sizeof(int), [](const void*
    x, const void* y)
    {
        int arg1 = *static_cast<const int*>(x);
        int arg2 = *static_cast<const int*>(y);
        if (arg1 < arg2)
        {
            return -1;
        }
        if (arg1 > arg2)
        {
            return 1;
        }
        return 0;
    });
}
```

After exploring sorting algorithms and their role in organizing data efficiently, let's move on to the next key concept: procedural generation. By leveraging procedural generation techniques, we create dynamic game elements, enhancing the variety and complexity of the experience.

## Procedural generation

Procedural generation in game development refers to the creation of game content based on algorithms or rules. For example, dynamically generating a game level in real time, rather than pre-crafting each element in the level, can bring variation and unpredictability to the gameplay. This approach enhances replayability and provides endless possibilities, as well as reducing development time.

Procedural generation may be based on a wide range of algorithms and rules tailored to specific needs and situations. Different methods are employed based on the desired outcome, whether it's creating randomized levels, generating unique characters, or building dynamic environments. The choice of algorithm can vary depending on factors like complexity, performance, or aesthetic goals.

In this section, we introduce the random acyclic maze generator algorithm as an example of procedural generation. It generates mazes through randomization, ensuring the generated maze is acyclic without loops while maintaining the connectivity and complexity of the maze.

The random acyclic maze generator algorithm accepts four parameters: the maze dimensions (rows and columns), along with the entry and exit points. It then uses the following steps to generate an acyclic maze:

- 1. Initialize the maze by blocking all grid cells with wall objects.
- 2. Set the entry and exit point cells based on the specified row and column numbers.
