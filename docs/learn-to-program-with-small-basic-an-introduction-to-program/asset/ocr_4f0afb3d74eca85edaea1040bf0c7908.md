```
8 ShowLocation() ' Gives feedback to the player
9 EndSub
```

# Listing 17-9: The NewGame() subroutine

You set the gameOver flag to 0 to because the game isn't over yet (line 2). You also set moveNumber to 0 because the player hasn't made any moves yet (line 3). You then find the program's path and assign it to the path variable. You'll use this variable when you draw the different icons on the treasure map. In line 6, you draw a new copy of the background image to erase the previous map. You then call CreateNewMap() to create and draw a new treasure map (line 7) and call ShowLocation() to give feedback to the player about her current location on the island. ShowLocation() updates the map to show the player's new location after she moves. You'll add these subroutines next.

# Create a New Treasure Map

The CreateNewMap() subroutine builds a 10x10 array to represent the treasure map. Each element in the array stores a number between 0 and 7. The number 0 means clear, 1 means grass, 2 means forest, 3 means volcano, 4 means cave, 5 means rain, 6 means flowers, and 7 means treasure. The CreateNewMap() subroutine is in Listing 17-10:

```
Sub CreateNewMap()
  For row = 1 To 10
    For col = 1 To 10
      map[row][col] = 0 ' Clears all cells
    EndFor
  EndFor

    objId = "1=1;2=1;3=1;4=1;5=1;6=1;7=1;8=1;9=2;10=2;11=2;12=2;13=2;14=2;15=2;16=2;17=3;18=3;19=4;20=4;21=5;22=5;23=6;24=6;25=7;26=7;27=6;28=0"
    count = 1 ' Points to first element in objId
  While (count < Array.GetItemCount(objId))
    row = Math.GetRandomNumber(10)
    col = Math.GetRandomNumber(10)
    If (map[row][col] = 0) Then ' Cell is clear
      map[row][col] = objId[count] ' Reserves the cell
      DrawObject()
      count = count + 1 ' Points to next element in objId
    EndIf
  EndWhile

    rowP = row ' Player's current row
    colP = col ' Player's current column
EndSub
```

# Listing 17-10: The CreateNewMap() subroutine