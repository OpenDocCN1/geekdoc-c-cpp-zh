# The Position Class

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

# The Board Class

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