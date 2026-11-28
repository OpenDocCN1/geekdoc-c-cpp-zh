
break
else:
    print("Invalid choice. Please enter 1, 2, or 3.")

## Explanation

- The user is presented with three options: encrypt a file, decrypt a file, or exit the program.
- For both encryption and decryption:
  - The user is asked for the file path, and the file content is read.
  - The user provides the shift value (encryption key).
  - The content is encrypted or decrypted, and the result is saved to a new file.
- The program continues to run until the user chooses to exit.

## Step 5: Running the Program

You can run the program by calling the main() function. The program will allow you to interactively choose operations on files.

```
if __name__ == "__main__":
    main()
```

When the script is executed, the program will display the menu and allow you to encrypt or decrypt files as described.

## Step 6: Enhancements and Further Exploration

While the Caesar Cipher is a basic encryption method, there are several ways to enhance this project:

- 1. Use Advanced Encryption Algorithms:
  - Implement AES (Advanced Encryption Standard) or RSA for more secure encryption.
  - You can use the pycryptodome library in Python to work with AES encryption.

- 2. Add Password-Based Encryption:
  - Allow users to enter a password to generate a unique encryption key, making the process more secure.

- 3. Error Handling and Validation:
  - Add validation for input values (e.g., ensuring that the shift value is an integer).
  - Handle cases where the file might not be a valid text file or is empty.

- 4. Graphical User Interface (GUI):
  - Create a GUI for the program using Tkinter to allow users to select files and input encryption keys more easily.

## Conclusion

In this project, we built a simple **File Encryption Tool** using the **Caesar Cipher** algorithm. We implemented basic encryption and decryption functionality, along with file handling to read from and write to text files. This project provided a good introduction to the concepts of encryption and data security, and it serves as a foundation for more advanced encryption techniques.

By exploring encryption methods and enhancing the tool with additional features, you can develop a more robust and secure file encryption program.

## Project 4: Tic-Tac-Toe Game

In this project, we will implement a **Tic-Tac-Toe** game using a text-based interface in Python. Tic-Tac-Toe is a classic two-player game played on a 3x3 grid. The game alternates between two players, 'X' and 'O,' who take turns marking their symbols in the empty grid. The goal is to get three of your marks in a row, either horizontally, vertically, or diagonally, before your opponent does.

The goal of this project is to build a simple game that:

- Allows two players to take turns.
- Validates user input to ensure the moves are within bounds and that no cell is occupied.
- Checks for a winner or a draw after each move.
- Displays the game board after each move to keep the players updated on the state of the game.

## Step-by-Step Guide to Build the Tic-Tac-Toe Game

We will break down the process of creating this game into the following steps:

- 1. **Setting Up the Game Board**
- 2. **Displaying the Game Board**
- 3. **Handling Player Turns**
- 4. **Checking for a Winner**
- 5. **Checking for a Draw**

## 6. Putting It All Together

## Step 1: Setting Up the Game Board

The game board will be represented as a 3x3 grid, and we can use a list of lists in Python to store it. Each cell in the grid will be initialized as an empty string, and players will replace these empty spots with either 'X' or 'O' as they take turns.

```
def initialize_board():
    return [[' ' for _ in range(3)] for _ in range(3)]
```

### Explanation

- We define a function `initialize_board()` that returns a 3x3 list (board) with each element initialized to a space ' ' .

## Step 2: Displaying the Game Board

After each move, we need to display the current state of the game board. We'll create a function that prints the board in a readable format.

```
def display_board(board):
    print("-------------")
    for row in board:
        print("|", "|".join(row), "|")
        print("----------")
```

### Explanation

- The display_board() function loops through each row in the board and prints it in a readable format with vertical lines separating the cells and horizontal lines separating the rows.

### Example output

```
--------
|X|O|X|
--------
|O|X|O|
--------
|X|O|X|
--------
```

## Step 3: Handling Player Turns

Next, we need to handle player turns. Each player will choose a cell to place their mark. We'll prompt the user to enter a row and column index, and we'll ensure that the move is valid (i.e., the cell is empty and within bounds).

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

### Explanation

- The player_turn() function takes the board and the current player ('X' or 'O') as arguments.
- It prompts the player to input a row and column index for their move.
- If the chosen cell is empty (' '), the player's mark is placed there. Otherwise, the player is asked to try again.
- The try-except block ensures that invalid input (non-integer values or out-of-bounds indexes) is handled gracefully.

## Step 4: Checking for a Winner

We need a function to check if either player has won the game. A player wins if they manage to get three of their marks in a row, either horizontally, vertically, or diagonally.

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

### Explanation

- The check_winner() function checks each row, column, and diagonal to see if all cells contain the current player's mark.
- The function returns True if the player has won and False otherwise.

## Step 5: Checking for a Draw

A draw occurs if all cells are filled, but no player has won. We can check for a draw by ensuring there are no empty cells ( ' ' ) left on the board and that no winner has been found.

```
def check_draw(board):
    return all(cell != ' ' for row in board for cell in row)
```

### Explanation

- The check_draw() function checks if there are any empty cells remaining on the board. If there are no empty cells and no winner has been determined, it returns True, indicating a draw.

## Step 6: Putting It All Together

Now, we will combine all the individual functions into a complete game loop that will run until a player wins or the game ends in a draw.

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

### Explanation

- The main() function initializes the game board and sets the starting player to 'X'.
