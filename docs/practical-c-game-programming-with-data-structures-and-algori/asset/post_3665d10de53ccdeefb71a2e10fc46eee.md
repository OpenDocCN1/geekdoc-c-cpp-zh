
2. Remove the selected item from the collection:
- Swapping the selected item with the last item in the list, and then reducing the size of the list by one. This operation ensures the removal is done in O(1) time.
- Alternatively, you can use a data structure, a linked list, for example, that supports efficient removals.
3. Select the second item from the modified collection (which now has the size n-1).

Repeat steps 2 and 3 until the desired number of items has been selected.

The complexity of the weighted random selection algorithm is O(n).

We introduce a new member function, ExclusiveSelect, to the Selector class. This function accepts four parameters:

- Options, which is an array representing the available options for selection.
- ArraySize, which indicates the length of both Options.
- Selected, which outputs an array. The selected items will be stored in this array once the selection operation is done.
- SelectedCount, which specifies the number of items the function should select. It also determines the length of the Selected array, which contains the selected items for output.

The ExclusiveSelect function returns true if it completes successfully; otherwise, it returns false.

The following code snippet, used in Demo3b, presents the C++ implementation of the ExclusiveSelect function in the Selector class:

```
#pragma once
#include "Random.h"

class Selector
{
...

public:
...

/* Function: ExclusiveRandomSelect
   Parameters:
   Options: array which contains the optional items
   ArraySize: size of the Options array
   Selected: array which contains the selected items
SelectedCount: size of the Selected array
Returns true if succeeded or false if failed.
*/
template<typename T>
static bool ExclusiveSelect(T Options[], int ArraySize, T Selected[],
int SelectedCount)
{
if (ArraySize <= 0 || SelectedCount > ArraySize)
{
return false;
}
//Clone the Options into a buffer
T *optionsBuffer = new T[ArraySize];
int size = sizeof(T) * ArraySize;
memcpy_s(optionsBuffer, size, Options, size);
//Loop to select the needed number of items
for (int i = 0; i < SelectedCount; ++i)
{
int index = _random.NextInt(0, ArraySize);
//Swap the selected item and the last item
T temp = optionsBuffer[index];
optionsBuffer[index] = optionsBuffer[ArraySize - 1];
optionsBuffer[ArraySize - 1] = temp;
Selected[i] = temp;
//Decrement the array size
ArraySize--;
}
//Free memory of the buffer
delete[] optionsBuffer;
return true;
};
```

Let's look at the next demo project, Demo3b, which uses the new ExclusiveSelect function to randomly select two spawn points out of three to spawn two characters.

## Demo3b: Exclusive random selection

Demo3b illustrates how the ExclusiveRandomSelect function is used to place two characters at two distinct spawn points without overlapping. In other words, the ExclusiveRandomSelect function ensures that the characters do not spawn at the same location.

![](img/175d555d71dc6eb73bedfa229b3f8dfe_105_0.png)

Figure 3.3 – Spawning two characters with the ExclusiveRandomSelect function

At the core of Demo3b is the PlaceCharacter function, which calls the static member function ExclusiveRandomSelection of the Selector class. Once the spawn point positions are successfully filled in the SelectedPositions array, they are assigned to the characters' Position field to relocate them.

Open the Demo3b.cs source code file and take a close look at the function's implementation in detail:

```
void Demo3b::PlaceCharacters()
{
    Vector3 selectedPositions[2];

    //Select two out of the three spawn points
    if(Selector::ExclusiveRandomSelect(SpawnPoints, 3, selectedPositions,
        2))
    {
        //Relocate the two characters at positions of the two selected spawn
        points
        Character1->Position = selectedPositions[0];
        Character2->Position = selectedPositions[1];
    }
}
```

By mastering the previously introduced randomization-related algorithms, you will be able to apply dynamic gameplay development skills and enhance your game's entertainment value for players. Let's now move on to the next exciting topic, shuffling, which still needs to utilize the function of random number generation.

## Shuffling for randomization

Shuffling is the process of rearranging elements in a collection, an array, for example, in a random order. It must ensure that each possible ordering of the elements is equally likely. In game development, shuffling is often used to introduce unpredictability and variety, enhancing the gameplay experience. Here are a couple of use cases:

- Card games: In card games like Poker and Blackjack, shuffling is essential to randomize the order of cards in a deck. It ensures fairness and unpredictability, providing a new experience in each game session.
- Randomized loot or item drops: Many games, especially RPGs and action-adventure games, use shuffling to randomize loot or item drops. When a player defeats an enemy or opens a treasure chest, the game might shuffle a list of possible rewards to determine which item the player receives.
- Randomized level design: In procedurally generated games, such as Hades (2019), Spelunky (2008), or Enter the Gungeon (2016), shuffling is often used to randomize the order or placement of rooms, enemies, and obstacles within levels. The game may have a set of pre-designed rooms or sections that are shuffled to create a unique layout each time a player starts a new game or enters a new level.

We are going to introduce a simple shuffling algorithm, the Fisher-Yates shuffle, which can randomly and efficiently shuffle items of an array. The algorithm includes three main steps:

1. Initializing: Start with an array of n elements.
2. Shuffling:
   1. Iterate through the list from the last element to the first.
   2. For each item i, generate a random index j such that 0 ≤ j ≤ i.
   3. Swap the items at indices i and j.
3. Output the first k items.

The complexity of the Fisher-Yates shuffle algorithm is O(n).

We create a new class, Shuffler, which includes a static member function called FisherYateShuffle. This function takes four parameters:

- Items, which is an array representing the collection of items.
- Size, which indicates the length of the Items array.
- SelectedItems, which is an output array. The picked items will be filled in this array after shuffling.
- SelectedSize, which specifies the number of items the function should pick. It also determines the length of the Selected array, which contains the picked items for output.

The FisherYateShuffle function returns true if it completes successfully; otherwise, it returns false.

The following code snippet shows the C++ implementation of the Shuffler class and its member function FisherYateShuffle:

```
#pragma once
#include "Random.h"
class Shuffler
{
private:
    static Random _random;
public:
    /* Function: FisherYateShuffle
    Parameters:
    Array: array which contains the items to be shuffled
    ArraySize: size of the items array
    PickedItems: array which stores the picked items when completion
    PickedSize: size of the pickedItems array
    Returns: true-succeeded, false-failed
    */
    template<typename T>
    static bool FisherYateShuffle(T Items[], int Size, T PickedItems[], int PickedSize)
{
if (Size <= 0 || PickedSize > Size)
{
return false;
}
//Shuffle the items
for (int i = Size - 1; i >= 0; --i)
{
int j = _random.NextInt(0, i);
T temp = Items[j];
Items[j] = Items[i];
Items[i] = temp;
}
//Fill up the output array with the selected number of items
for (int k = 0; k < PickedSize; ++k)
{
PickedItems[k] = Items[k];
}
return true;
};
// create the random instance for generating random numbers
Random Shuffler::_random = (unsigned long)std::time(nullptr);
```

Now that we've introduced the Fisher-Yates shuffling algorithm and its implementation, let's see it in action. In the next section, we'll explore the Demo3c project, which applies this algorithm to shuffle cards efficiently.

## Demo3c: Fisher-Yates shuffling

Demo3c illustrates the use of the Fisher-Yates shuffle algorithm to randomize a deck of poker cards and display the top 13 cards on the screen (see Figure 3.4). Clicking the left mouse button will reshuffle the deck.
