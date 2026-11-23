As always, in order to do input, we'll need to insert the following import statement that enables us to work with input and message dialogs:

```
```java
import static javax.swing.JOptionPane.*;
```
```

Remember that the input received from an input dialog is always a String value. Thus, we'll create a String variable to hold the input we receive when the player guesses.

```
```java
import static javax.swing.JOptionPane.*;
String input;
```
```

We'll also need an int variable to hold the result we obtain when we convert the player's guess from a String value to an int value. For now, we'll initialize this variable to zero:

```
```java
import static javax.swing.JOptionPane.*;
String input;
int guess;
guess = 0;
```
```

Next, let's declare a variable to hold the secret number and initialize it to a random integer from 1 to 10:

```
```java
import static javax.swing.JOptionPane.*;
String input;
int guess;
guess = 0;
int secret;
secret = int( random(1, 11) );
```
```

In our input dialog, we'll start by prompting the player to guess a number from 1 to 10. We'll also use a String variable to hold this prompt:

```
```java
import static javax.swing.JOptionPane.*;
String input;
int guess;
guess = 0;
int secret;
secret = int( random(1, 11) );
```
```