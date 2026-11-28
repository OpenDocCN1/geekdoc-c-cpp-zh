
## The Position Class

The following is the code for the **Position** class:

```
public class Position
{
	public int Row { get; }
	public int Column { get; }

	public Position(int row, int column)
	{
		Row = row;
		Column = column;
	}
}
```

This class is also quite simple. It just defines **Row** and **Column** properties. I have intentionally made this class immutable—everything in it is read-only, once it gets past creation time. Immutability has a number of advantages, including knowing that you can be certain nobody is going to modify it after the fact. (They can create a new instance to place in a variable, but cannot modify an instance.)

This class doesn’t bother verifying that the row and column are legitimate locations on the board. It wouldn’t be unreasonable to do so, but I opted not to.

## The Board Class

The **Board** class is substantially trickier:

```
public class Board
{
	private State[,] state;
	public State NextTurn { get; private set; }

	public Board()
	{
		state = new State[3, 3];
		NextTurn = State.X;
	}

	public State GetState(Position position)
	{
		return state[position.Row, position.Column];
	}

	public bool SetState(Position position, State newState)
	{
		if (newState != NextTurn) return false;
		if (state[position.Row, position.Column] != State.Undecided) return false;

		state[position.Row, position.Column] = newState;
		SwitchNextTurn();
		return true;
	}

	private void SwitchNextTurn()
	{
		if (NextTurn == State.X) NextTurn = State.O;
		else NextTurn = State.X;
	}
}
```

The central aspect of this class is the **State[,]** state instance variable. Everything else is built around that. (The other property in this class is the **NextTurn** property, which determines whose turn is next.)

Since we don’t want other parts of the system to be able to reach in and directly manipulate the current state of the board, we provide a getter and setter method for the state of any spot on the board. I would have used a property, but I needed to know what position on the board we were asking about. Properties don’t support supplying a parameter like that, so I had to fall back to plain getter and setter methods with the position supplied directly as a parameter.

The SetState method is somewhat tricky. If you are trying to go out of turn, it rejects you. If you are trying to play in a square that is already filled, it rejects you. Besides just setting the new state, this method also does maintenance work to make sure that it flips the next turn over to the other player.

## The WinChecker Class

The WinChecker class has the logic to determine if (a) either X or O has won, and (b) if the board is full, resulting in a draw:

```
public class WinChecker
{
    public State Check(Board board)
    {
        if (CheckForWin(board, State.X)) return State.X;
        if (CheckForWin(board, State.O)) return State.O;
        return State.Undecided;
    }

    private bool CheckForWin(Board board, State player)
    {
        for (int row = 0; row < 3; row++)
            if (AreAll(board, new Position[] {
                new Position(row, 0),
                new Position(row, 1),
                new Position(row, 2) }, player))
                return true;

        for (int column = 0; column < 3; column++)
            if (AreAll(board, new Position[] {
                new Position(0, column),
                new Position(1, column),
                new Position(2, column) }, player))
                return true;

        if (AreAll(board, new Position[] {
                new Position(0, 0),
                new Position(1, 1),
                new Position(2, 2) }, player))
            return true;

        if (AreAll(board, new Position[] {
                new Position(2, 0),
                new Position(1, 1),
                new Position(0, 2) }, player))
            return true;

        return false;
    }

    private bool AreAll(Board board, Position[] positions, State state)
    {
        foreach(Position position in positions)
            if (board.GetState(position) != state) return false;
        return true;
    }

    public bool IsDraw(Board board)
    {
        for (int row = 0; row < 3; row++)
            for (int column = 0; column < 3; column++)
                if (board.GetState(new Position(row, column)) == State.Undecided) return false;
        return true;
    }
}
```

This code isn't quite as bad as it looks. The bulk of it is in checking to see if a win has been reached along the rows, the columns, and then the diagonals. This same logic is reused for both X and O, so it is called from the main **Check** method for each player. I pulled out the logic to actually iterate through all positions to see if they're equal to a separate method (**AreAll**).

The **IsDraw** method at the bottom simply computes whether the board is a draw or not yet, which is defined as it not being a draw if we can find a single cell that isn't full. If we can't, it is a draw.

## The Renderer Class

The following code is for the **Renderer** class:

```
public class Renderer
{
	public void Render(Board board)
	{
		char[,] symbols = new char[3, 3];
		for (int row = 0; row < 3; row++)
			for (int column = 0; column < 3; column++)
				symbols[row, column] = SymbolFor(board.GetState(new Position(row, column)));
		
		Console.WriteLine($"{symbols[0, 0]} | {symbols[0, 1]} | {symbols[0, 2]}");
		Console.WriteLine("---+---+---");
		Console.WriteLine($"{symbols[1, 0]} | {symbols[1, 1]} | {symbols[1, 2]}");
		Console.WriteLine("---+---+---");
		Console.WriteLine($"{symbols[2, 0]} | {symbols[2, 1]} | {symbols[2, 2]}");
	}
	
	private char SymbolFor(State state)
	{
		switch(state)
		{
			case State.O: return 'O';
			case State.X: return 'X';
			default: return ' ';
		}
	}
	
	public void RenderResults(State winner)
	{
		switch (winner)
		{
			case State.O:
			case State.X:
				Console.WriteLine(SymbolFor(winner) + " Wins!");
				break;
			case State.Undecided:
				Console.WriteLine("Draw!");
				break;
		}
	}
}
```

There are two public methods in this, and one utility method. **Render** builds a 3x3 array of what symbols should be used for each slot in the display, then uses a heavy dose of string interpolation to draw the board. RenderResults just prints out who won. They both draw on the SymbolFor utility method, which simply converts a State to a char. Interestingly, this allows me to change the symbols for X and O in only one place. (We could play 1's and 0's instead of X's and O's, for example.)

## The Player Class

The following is the code for the Player class:

```csharp
public class Player
{
    public Position GetPosition(Board board)
    {
        int position = Convert.ToInt32(Console.ReadLine());
        Position desiredCoordinate = PositionForNumber(position);
        return desiredCoordinate;
    }

    private Position PositionForNumber(int position)
    {
        switch (position)
        {
            case 1: return new Position(2, 0); // Bottom Left
            case 2: return new Position(2, 1); // Bottom Middle
            case 3: return new Position(2, 2); // Bottom Right
            case 4: return new Position(1, 0); // Middle Left
            case 5: return new Position(1, 1); // Middle Middle
            case 6: return new Position(1, 2); // Middle Right
            case 7: return new Position(0, 0); // Top Left
            case 8: return new Position(0, 1); // Top Middle
            case 9: return new Position(0, 2); // Top Right
            default: return null;
        }
    }
}
```

In a nutshell, this simply gets a number from the user (ignoring bad input) and then converts a digit to a Position object. The positions are arranged like the number pad on a keyboard.

It is worth noting that the GetPosition method never actually uses the board parameter it is given, and could have been skipped. I opted to include it, partly because I'm thinking about how we could extend the game to include other types of players, especially a computer AI player. An AI would definitely make use of this parameter, since it can't see the screen to make its decisions. Structuring my Player class and its GetPosition method this way allows me to switch to a completely different implementation of Player without requiring the rest of the program to change how they interact with it. (We haven't talked about interfaces yet (Chapter 24) but I'd be using one here if we had.)

## The Driver Program

The last part is the driver program, which assembles everything else together and runs the game:

```csharp
public class Program
{
    static void Main(string[] args)
    {
        Board board = new Board();
        WinChecker winChecker = new WinChecker();
        Renderer renderer = new Renderer();
        Player player1 = new Player();
        Player player2 = new Player();

        while(!winChecker.IsDraw(board) && winChecker.Check(board) == State.Undecided)
        {
            renderer.Render(board);
```
