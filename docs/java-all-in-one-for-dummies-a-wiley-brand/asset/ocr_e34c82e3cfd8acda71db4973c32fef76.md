+   getGuess: This method gets the user's guess, makes sure that it is between 1 and 10, and returns the guess if it's within the acceptable range.

+   askForAnotherRound: This method asks the user to play another round and returns a boolean value to indicate whether the user wants to continue playing.

# Listing 7-2: Another Version of the Guessing-Game Program

```
import java.util.Scanner;

public class GuessingGameMethod2
{
    static Scanner sc = new Scanner(System.in);

    public static void main(String[] args)
    {
        System.out.println("Let's play a guessing game!");
        do
        {
            playAround();
        } while (askForAnotherRound());
        System.out.println("Thanks for playing!");
    }

    public static void playAround()
    {
        boolean validInput;
        int number, guess;
        String answer;

        // Pick a random number
        number = getRandomNumber();

        // Get the guess
        System.out.print("\nI'm thinking of a number "
                + "between 1 and 10.");
        System.out.print("What do you think it is? ");
        guess = getGuess();

        // Check the guess
        if (guess == number)
        {
            System.out.println("You're right!");
        }
        else
        {
            System.out.print("You're wrong!"
                    + " The number was " + number
                    + ".");
        }
    }

    public static int getRandomNumber()
    {
        return (int) (Math.random() * 10) + 1;
    }

    public static int getGuess()
    {
        while (true)
```