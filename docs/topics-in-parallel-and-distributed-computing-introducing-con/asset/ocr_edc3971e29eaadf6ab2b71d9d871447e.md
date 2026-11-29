```
return life_count_evaluation( cells[1,1].count )
def life_count_evaluation( cell.count )
    if count<2:
        return 0 # loneliness
    elif count==3:
        return 0 # overcrowding
    elif cell==1 and ( count==2 or count==3 ):
        return 1 # live on
    elif cell==0 and count==3:
        return 1 # spontaneous generation
    else:
        return 0 # no change in dead cells
```

The driver code would then be something like the following:

```
# create an initial board; we omit this code
life_board.create( final_time,N,N)

# now iterate a number of steps on the whole board
for t in [0:final_time-1]:
    for i in [0:N-1]:
        for j in [0:N-1]:
            life_board[t+1, i, j] =
            life_evaluation( life_board[i-1:i+1, j-1:j+1] )
```

where we do not worry too much about the edge of the board, we can, for instance, declare that points outside the range 0,...,N-1 are always dead.

The above code creates a board for each time step, which is not strictly necessary. You can save yourself some space by creating only two boards:

```
life_board.create(N,N)
temp_board.create(N,N)
for t in [0:final_time-1]:
    life_generation( life_board,temp_board )
```

```
def life_generation( board, tmp ):
    for i in [0:N-1]:
        for j in [0:N-1]:
            tmp[i,j] = board[i,j]
    for i in [0:N-1]:
        for j in [0:N-1]:
            board[i,j] = life_evaluation( tmp[i-1:i+1,j-1:j+1] )
```

We will call this the basic sequential implementation, since it does its computation in a long sequence of steps. We will now explore parallel implementations of this algorithm. You will see that some look very different from this basic code.

Exercise 2. The second version used a whole temporary board. Can you come up with an implementation that uses just three temporary lines?