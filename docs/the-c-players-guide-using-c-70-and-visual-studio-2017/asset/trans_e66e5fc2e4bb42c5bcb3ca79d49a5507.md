

## 位置 类

以下是 **位置** 类的代码：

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

这个类也很简单。它只是定义了 **行** 和 **列** 属性。我特意将此类设计为不可变的——在创建完成后，其中的所有内容都是只读的。不可变性有许多优点，包括可以确定没有人会在之后修改它。（他们可以创建一个新实例放入变量中，但不能修改现有实例。）

这个类并不验证行和列是否是棋盘上的合法位置。这么做也并非不合理，但我选择不这么做。

## 棋盘 类

**棋盘** 类要棘手得多：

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

这个类的核心是 **状态[,]** 实例变量。其他一切都围绕它构建。（这个类中的另一个属性是 **下一步** 属性，它决定谁下一步。）

由于我们不希望系统的其他部分能够直接访问并操纵棋盘的当前状态，我们为棋盘上任何位置的状态提供了 getter 和 setter 方法。我本想使用属性，但需要知道我们询问的是棋盘上的哪个位置。属性不支持传递这样的参数，所以我不得不退回到使用普通的 getter 和 setter 方法，直接将位置作为参数提供。

SetState 方法有些棘手。如果你试图超出轮序行动，它会拒绝你。如果你试图在已经填充的方格下棋，它也会拒绝你。除了设置新状态外，此方法还执行维护工作，以确保将下一步轮到另一位玩家。

## 胜负检查器 类

胜负检查器 类包含判断（a）X 或 O 是否获胜，以及（b）棋盘是否已满从而导致平局的逻辑：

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

这段代码看起来并没有那么糟糕。其大部分内容在于检查是否在行、列以及对角线上达成了胜利。相同的逻辑对 X 和 O 都适用，因此会为每个玩家从主 **检查** 方法调用。我将实际遍历所有位置以查看它们是否相等的逻辑提取到了一个名为 **全部匹配** 的单独方法中。

底部的 **是否平局** 方法简单地计算棋盘是否为平局，其定义为：如果能找到一个未填充的单元格，则不是平局。如果找不到，则是平局。

## 渲染器 类

以下是 **渲染器** 类的代码：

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

这里有两个公共方法和一个实用方法。**渲染** 构建一个 3x3 数组，指定显示中每个槽位应使用的符号，然后大量使用字符串插值来绘制棋盘。RenderResults 只是打印出谁赢了。两者都依赖于 SymbolFor 实用方法，它只是将 State 转换为 char。有趣的是，这让我只在一个地方就能更改 X 和 O 的符号。（例如，我们可以用 1 和 0 代替 X 和 O。）

## 玩家 类

以下是 **玩家** 类的代码：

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

简而言之，这只是从用户那里获取一个数字（忽略错误输入），然后将数字转换为 Position 对象。这些位置的排列方式类似于键盘上的数字键盘。

值得注意的是，**获取位置** 方法实际上从未使用过传入的 board 参数，本可以省略。我选择保留它，部分是因为我在思考如何扩展游戏以包含其他类型的玩家，尤其是计算机 AI 玩家。AI 肯定会使用这个参数，因为它无法看到屏幕来做决定。以这种方式构建我的 Player 类及其 GetPosition 方法，让我可以切换到完全不同的 Player 实现，而无需程序的其余部分更改与其交互的方式。（我们还没有讨论过接口（第 24 章），但如果讨论过，我会在这里使用一个。）

## 驱动程序

最后一部分是驱动程序，它将所有其他部分组装在一起并运行游戏：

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

