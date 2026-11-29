```
```cpp
bottomLeftOfSymbol = ' ';
if (BottomLeftOfOccupied == 1) bottomLeftOfSymbol = 'X';
else if (BottomLeftOfOccupied == -1) bottomLeftOfSymbol = 'O';
bottomCenterSymbol = ' ';
if (BottomCenterOccupied == 1) bottomCenterSymbol = 'X';
else if (BottomCenterOccupied == -1) bottomCenterSymbol = 'O';
bottomRightSymbol = ' ';
if (BottomRightOccupied == 1) bottomRightSymbol = 'X';
else if (BottomRightOccupied == -1) bottomRightSymbol = 'O';
```
```

And the set of cout statements outputs a printed version of the updated playing board.

```
```cpp
cout << endl << endl;
cout << " " << topLeftSymbol << " | " << topCenterSymbol << " | " << topRightSymbol << endl;
cout << "-----------" << endl;
cout << " " << centerLeftSymbol << " | " << centerCenterSymbol << " | " << centerRightSymbol << endl;
cout << "-----------" << endl;
cout << " " << bottomLeftSymbol << " | " << bottomCenterSymbol << " | " << bottomRightSymbol << endl;
cout << endl << endl;
```
```

The updated board is displayed thusly.

![](bbox=[0.38, 0.46, 0.6, 0.55])

After a move is made, we check to see if the player has won. A series of if-sentences checks to see if a row contains the player's marks, if a column contains the player's marks, or if a diagonal contains the player's marks.