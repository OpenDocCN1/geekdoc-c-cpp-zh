concatenate these constants to form variables containing the alternating patterns of black and white that are repeated to print a row of chessboard squares. For example, suppose your initial design for the chessboard looks like this:

![](bbox=[0.02, 0.17, 0.67, 0.8])

You can begin by defining constants for WHITE and BLACK that contain eight blanks and eight asterisks respectively, and then concatenate these together into variables that follow the patterns

```
WHITE + BLACK + WHITE + BLACK + WHITE + BLACK + WHITE + BLACK
```

and

```
BLACK + WHITE + BLACK + WHITE + BLACK + WHITE + BLACK + WHITE
```