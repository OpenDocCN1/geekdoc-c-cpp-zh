
else if (condition-2)
{
    Statement(s) to perform if condition-2 is true
}
else
{
    Statement(s) to perform if neither
    of the above conditions is true
}

However, we are actually allowed to add as many else if clauses as we would like:

if (condition-1)
{
    Statement(s) to perform if condition-1 is true
}
else if (condition-2)
{
    Statement(s) to perform if condition-2 is true
}
...
else if (condition-n)
{
    Statement(s) to perform if condition-n is true
}
else
{
    Statement(s) to perform if none of the above conditions is true
}

Thus, the if-else-if-else statement offers us the opportunity to test for what could even be an extensive list of mutually exclusive possibilities. This form of selection will become clearer after we look at some examples in the next several sections.

## Rock-Paper-Scissors Example: if-else-if-else

Start a new program by selecting File > New. Save this new program as Rock.

![](img/d1536b76dc9068b304a24b0563beff53_235_0.png)

Let's create a simple version of the “rock-paper-scissors” game.

![](img/d1536b76dc9068b304a24b0563beff53_235_1.png)

We'll start by picking a random integer from 1 to 3, storing it in an int variable, and displaying it in the console:

int integer;
integer = int( random(1, 4) );
println("integer is: " + integer);

When we run this program, we see that a 1, 2, or 3 is picked at random:

integer is: 1
or
integer is: 2
or
integer is: 3

If the randomly chosen integer is 1, let's have the computer pick “rock.” If the randomly chosen integer is 2, let’s have the computer pick “paper.” If the randomly chosen integer is 3, let’s have the computer pick “scissors.” For to create this logic, we could add the following three if statements:

int integer;
integer = int( random(1, 4) );
println("integer is: " + integer);

if (integer == 1)
{
  println("Computer picks: Rock!");
}

if (integer == 2)
{
  println("Computer picks: Paper!");
}

if (integer == 3)
{
  println("Computer picks: Scissors!");
}

Now, when we run our program, if the randomly chosen integer is 1, then the computer picks “rock.”

integer is: 1
Computer picks Rock!

If the randomly chosen integer is 2, then the computer picks “paper.”

integer is: 2
Computer picks Paper!

If the randomly chosen integer is 3, then the computer picks “scissors.”

integer is: 3
Computer picks Scissors!

However, what is undesirable about this version of our program is that Processing will always perform _all three_ if statements, even when it is not necessary to do so. For example, whenever the randomly chosen integer is 1, Processing performs the first if statement, and the computer picks “rock.” But Processing will also go on to test the conditions in the second and third if statements, even though these conditions can never be true when the integer chosen is 1.

true!
if (integer == 1)
{
    println("Computer picks: Rock!");
}

false
if (integer == 2)   <- test is performed even though it is not necessary
{
    println("Computer picks: Paper!");
}

false
if (integer == 3)   <- test is performed even though it is not necessary
{
    println("Computer picks: Scissors!");
}

Likewise, whenever the randomly chosen integer is 2, Processing will still unnecessarily go on to test the condition in the third if statement, even though this condition can never be true when the integer chosen is 2.

false
if (integer == 1)
{
    println("Computer picks: Rock!");
}

true!
if (integer == 2)
{
    println("Computer picks: Paper!");
}

false
if (integer == 3)   ← test is performed even though it is not necessary
{
    println("Computer picks: Scissors!");
}

Only *one* of these conditions can be true at any given time. Thus, as soon as one of these conditions is determined to be true, we would like Processing to *skip* any remaining conditions. Fortunately, this is precisely what happens if we use an if-else-if-else statement:

if (integer == 1)
{
    println("Computer picks: Rock!");
}

else if (integer == 2)
{
    println("Computer picks: Paper!");
}

else
{
    println("Computer picks: Scissors!");
}

Now, whenever we run this program and the randomly chosen integer is 1, Processing tests the condition in the if clause and determines it to be true, so the statement associated with the if clause is performed: computer picks “rock.” However, any else if or else clauses following the if clause will *not* be performed.

true
if (integer == 1)
{
    println("Computer picks: Rock!");
}

else if (integer == 2)
{
    ~~println("Computer picks: Paper!");~~
}

else
{
    ~~println("Computer picks: Scissors!");~~
}

On the other hand, whenever the randomly chosen integer is 2, the condition in the if clause is tested first and determined to be false, so the statement it contains is not performed. Processing then goes on to test the condition in the else if clause and determines it to be true, so the statement it contains is performed, and the computer chooses “paper.” However, any remaining else if or else clauses are skipped over. In this particular case, it is the else clause that is not performed.

false
if (integer == 1)
{
    println("Computer picks: Rock");
}
true!
else if (integer == 2)
{
    println("Computer picks: Paper");
}
else
{
    println("Computer picks: Scissors");
}

Such skipping over unnecessary conditions is sometimes known as **short-circuit evaluation**.

As in an if-else statement, the else clause of an if-else-if-else statement defines the default actions. These are the statements that are performed only when all the preceding conditions of the if clause and any else if clauses have already been determined to be false. In our program, if the randomly chosen integer has already been determined to be neither 1 nor 2, then the only remaining possibility is for the integer to be 3, and in this case, the computer should pick “scissors.” This is why the else clause was used for the “scissors” case.

false
if (integer == 1)
{
    println("Computer picks: Rock");
}
false
else if (integer == 2)
{
    println("Computer picks: Paper");
}
else
{
    println("Computer picks: Scissors");
}

Let's add a comment to clarify the default logic of our else clause:

else // integer is 3
{
  println("Computer picks: Scissors!");
}

Our program is now

int integer;
integer = int( random(1, 4) );
println("integer is: " + integer);

if (integer == 1)
{
  println("Computer picks: Rock!");
}
else if (integer == 2)
{
  println("Computer picks: Paper!");
}
else // integer is 3
{
  println("Computer picks: Scissors!");
}

When we run this program, we do indeed get the output to the console that we expect:

integer is: 1
Computer picks: Rock!

or

integer is: 2
Computer picks: Paper!

or

integer is: 3
Computer picks: Scissors!

We can visualize the logic of this if-else-if-else statement with the following flowchart:

![](img/d1536b76dc9068b304a24b0563beff53_241_0.png)

Save this Rock program. We will return to this example in the next section.

## Using the if-else-if-else Statement: A Graphical Example

We can easily alter our rock-paper-scissors program so that it instead draws a red square, blue circle, or yellow triangle.* Return to the Rock program. Select File > Save As and resave this program as Shapes.

![](img/d1536b76dc9068b304a24b0563beff53_241_1.png)

This Shapes program will randomly draw a yellow triangle, a red square, a blue circle, or a green triangle if we make the following changes to it:

int integer;
integer = int( random(1, 4) );
println("integer is: " + integer);

noStroke();

if (integer == 1)
{
  println("Red Square");
  fill(255, 0, 0);
  rect(0, 0, width, height);
}

* In 1923, Russian painter Wassily Kandinsky (1866–1944) did a survey at the famous Bauhaus art school in Germany and discovered a surprising tendency among his colleagues to assign these three colors to these three shapes. Believing this was evidence of a universal correspondence between these shapes and colors, Kandinsky used them in many of his works.
