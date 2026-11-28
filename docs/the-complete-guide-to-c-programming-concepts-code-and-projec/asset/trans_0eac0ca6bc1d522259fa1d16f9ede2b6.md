

break
else:
    print("Invalid choice. Please enter 1, 2, or 3.")

## 解释

- 用户将看到三个选项：加密文件、解密文件或退出程序。
- 对于加密和解密操作：

  - 系统会提示用户输入文件路径，并读取文件内容。

  - 用户提供移位值（加密密钥）。

  - 内容被加密或解密，结果保存到新文件中。

- 程序将持续运行，直到用户选择退出。

## 步骤 5：运行程序

可以通过调用 main() 函数来运行程序。程序将允许您交互式地选择对文件的操作。

```
if __name__ == "__main__":
    main()
```

执行脚本时，程序将显示菜单，并允许您按上述说明加密或解密文件。

## 步骤 6：增强与进一步探索

虽然凯撒密码是一种基本的加密方法，但有多种方式可以增强此项目：

- 1. 使用高级加密算法：

  - 实现 AES（高级加密标准）或 RSA 以实现更安全的加密。

  - 您可以在 Python 中使用 pycryptodome 库来处理 AES 加密。

- 2. 添加基于密码的加密：

  - 允许用户输入密码以生成唯一的加密密钥，使过程更加安全。

- 3. 错误处理与验证：

  - 为输入值添加验证（例如，确保移位值是整数）。

  - 处理文件可能不是有效文本文件或为空的情况。

- 4. 图形用户界面（GUI）：

  - 使用 Tkinter 为程序创建 GUI，以便用户更轻松地选择文件和输入加密密钥。

## 结论

在本项目中，我们使用 **凯撒密码** 算法构建了一个简单的 **文件加密工具**。我们实现了基本的加密和解密功能，以及用于读取和写入文本文件的文件处理功能。本项目很好地介绍了加密和数据安全的概念，并为更高级的加密技术奠定了基础。

通过探索加密方法并用额外功能增强工具，您可以开发出更强大、更安全的文件加密程序。

## 项目 4：井字棋游戏

在本项目中，我们将使用 Python 中的文本界面实现一个 **井字棋** 游戏。井字棋是一种经典的双人游戏，在 3x3 网格上进行。游戏在两名玩家 'X' 和 'O' 之间交替进行，他们轮流在空网格中标记自己的符号。目标是在对手之前，水平、垂直或对角线上连成三个自己的标记。

本项目的目标是构建一个简单的游戏，该游戏：

- 允许两名玩家轮流进行。

- 验证用户输入，确保移动在范围内且没有单元格被占用。

- 每次移动后检查是否有获胜者或平局。

- 每次移动后显示游戏棋盘，让玩家了解游戏状态。

## 构建井字棋游戏的分步指南

我们将创建此游戏的过程分解为以下步骤：

- 1. **设置游戏棋盘**

- 2. **显示游戏棋盘**

- 3. **处理玩家回合**

- 4. **检查获胜者**

- 5. **检查平局**

## 6. 综合所有内容

## 步骤 1：设置游戏棋盘

游戏棋盘将表示为 3x3 网格，我们可以使用 Python 中的列表嵌套列表来存储它。网格中的每个单元格将初始化为空字符串，玩家将在轮流进行时用 'X' 或 'O' 替换这些空位。

```
def initialize_board():
    return [[' ' for _ in range(3)] for _ in range(3)]
```

### 解释

- 我们定义一个名为 `initialize_board()` 的函数，它返回一个 3x3 列表（棋盘），每个元素都初始化为空格 ' ' 。

## 步骤 2：显示游戏棋盘

每次移动后，我们需要显示游戏棋盘的当前状态。我们将创建一个以可读格式打印棋盘的函数。

```
def display_board(board):
    print("-------------")
    for row in board:
        print("|", "|".join(row), "|")
        print("----------")
```

### 解释

- display_board() 函数遍历棋盘中的每一行，并以可读格式打印，用垂直线分隔单元格，用水平线分隔行。

### 示例输出

```
--------
|X|O|X|
--------
|O|X|O|
--------
|X|O|X|
--------
```

## 步骤 3：处理玩家回合

接下来，我们需要处理玩家回合。每个玩家将选择一个单元格来放置自己的标记。我们将提示用户输入行和列索引，并确保移动有效（即单元格为空且在范围内）。

```
def player_turn(board, player):
    while True:
        try:
            row = int(input(f"Player {player}, enter the row (0-2): "))
            col = int(input(f"Player {player}, enter the column (0-2): "))
            if board[row][col] == ' ':
                board[row][col] = player
                break
            else:
                print("This cell is already occupied. Try again.")
        except (ValueError, IndexError):
            print("Invalid input. Please enter row and column values between 0 and 2.")
```

### 解释

- player_turn() 函数将棋盘和当前玩家（'X' 或 'O'）作为参数。

- 它提示玩家输入其移动的行和列索引。

- 如果所选单元格为空（' '），则将玩家的标记放置在那里。否则，要求玩家重试。

- try-except 块确保无效输入（非整数值或超出范围的索引）得到优雅处理。

## 步骤 4：检查获胜者

我们需要一个函数来检查任一玩家是否获胜。如果玩家设法在一行、一列或一条对角线上连成三个自己的标记，则该玩家获胜。

```
def check_winner(board, player):
    # Check rows
    for row in board:
        if all(cell == player for cell in row):
            return True

    # Check columns
    for col in range(3):
        if all(board[row][col] == player for row in range(3)):
            return True

    # Check diagonals
    if all(board[i][i] == player for i in range(3)) or all(board[i][2 - i] == player for i in range(3)):
        return True

    return False
```

### 解释

- check_winner() 函数检查每一行、每一列和每一条对角线，以查看所有单元格是否都包含当前玩家的标记。

- 如果玩家获胜，函数返回 True，否则返回 False。

## 步骤 5：检查平局

如果所有单元格都已填满但没有玩家获胜，则发生平局。我们可以通过确保棋盘上没有剩余空单元格（' '）且未找到获胜者来检查平局。

```
def check_draw(board):
    return all(cell != ' ' for row in board for cell in row)
```

### 解释

- check_draw() 函数检查棋盘上是否有剩余空单元格。如果没有空单元格且未确定获胜者，则返回 True，表示平局。

## 步骤 6：综合所有内容

现在，我们将所有单独的函数组合成一个完整的游戏循环，该循环将运行直到某个玩家获胜或游戏以平局结束。

```
def main():
    board = initialize_board()
    current_player = 'X'

    while True:
        display_board(board)
        player_turn(board, current_player)

        if check_winner(board, current_player):
            display_board(board)
            print(f"Player {current_player} wins!")
            break

        elif check_draw(board):
            display_board(board)
            print("It's a draw!")
            break

        # Switch player
        current_player = 'O' if current_player == 'X' else 'X'

if __name__ == "__main__":
    main()
```

### 解释

- main() 函数初始化游戏棋盘并将起始玩家设置为 'X'。

