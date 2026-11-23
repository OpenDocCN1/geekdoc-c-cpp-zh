
## Using the if-else-if-else Statement: Types of Angles

Angles are sometimes classified according to the following five types:

![](img/d1536b76dc9068b304a24b0563beff53_249_0.png)

| Type of Angle | Description |
|---|---|
| Acute | less than 90° |
| Right | 90° exactly |
| Obtuse | greater than 90° but less than 180° |
| Straight | 180° exactly |
| Reflex | greater than 180° |

Let's write a program to draw and classify an angle as one of these types. Return to the DrawAngle program from Chapter 3. Select File > Save As and resave this program as AngleTypes.

![](img/d1536b76dc9068b304a24b0563beff53_249_1.png)

Our current version of the program is

```
import static javax.swing.JOptionPane.*;
size(200, 200);
int degrees;
degrees = int( showInputDialog("Enter angle in degrees:" ) );
println("angle: " + degrees + char(176));
noFill();
strokeWeight(3);
arc(width / 2, height / 2, 150, 150, -radians(degrees), 0, PIE);
stroke(255, 255, 255);
arc(width / 2, height / 2, 150, 150, -radians(degrees), 0);
```

When we run this program, the user enters an angle measure in degrees:

![](img/d1536b76dc9068b304a24b0563beff53_249_2.png)

This entry is displayed back to the user in the console,

angle: 60°

and a representation of this angle is drawn on the canvas:

![](img/d1536b76dc9068b304a24b0563beff53_250_0.png)

Now, let's add an if-else-if-else statement to identify the type of angle entered:

```
import static javax.swing.JOptionPane.*;
size(200, 200);

int degrees;
degrees = int( showInputDialog("Enter angle in degrees:" ) );
println("angle: " + degrees + char(176));

noFill();
strokeWeight(3);
arc(width / 2, height / 2, 150, 150, -radians(degrees), 0, PIE);

stroke(255, 255, 255);
arc(width / 2, height / 2, 150, 150, -radians(degrees), 0);

if (degrees < 90)
{
    println("acute angle");
}

else if (degrees == 90)
{
    println("right angle");
}

else if (degrees < 180)
{
    println("obtuse angle");
}

else if (degrees == 180)
{
    println("straight angle");
}

else // greater than 180
{
    println("reflex angle");
}
```

We can visualize the logic of this if-else-if-else statement as the following flowchart:

![](img/d1536b76dc9068b304a24b0563beff53_251_0.png)

When we run this program, the user enters an angle:

![](img/d1536b76dc9068b304a24b0563beff53_251_1.png)

A representation of this angle is drawn upon the canvas:

![](img/d1536b76dc9068b304a24b0563beff53_251_2.png)

However, now, not only the measure of the angle but also its type is displayed in the console:

```
angle: 135°
obtuse angle
```

Save and close the AngleTypes program.

## Logical Operations: AND (&&), OR (||)

Recall that a condition is an example of what is known as a Boolean expression in that it always evaluates to either true or false.

In Processing, we can combine Boolean expressions together into what are known as compound Boolean expressions. We can do this using two logical operators:

- 1) && The logical AND operator
- 2) || The logical OR operator

## Using Logical AND (&&): Rolling Two Dice

Given two conditions, we can require both of them to be true by joining them together using the && operator, which represents a logical AND operation. As an example of the logical AND (&&) operation, let's modify our Roll program so that we can roll a pair of dice. Return to the Roll program. Select File > Save As and save this program as RollDouble.

![](img/d1536b76dc9068b304a24b0563beff53_252_0.png)

We'll start by renaming our roll variable to roll1 and updating the console output accordingly:

```
int roll1;
roll1 = int( random(1, 7) );
println("Roll 1: " + roll1);

if ( roll1 == 6)
{
  println("You won!");
}
else
{
  println("Sorry, you lost.");
}
```

We'll use copy and paste to duplicate the first three lines of code. Next, we'll rename the roll1 variable in the duplicate lines of code to roll2 and update the console output accordingly so that our program is now the following:

```
int roll1;
roll1 = int( random(1, 7) );
println("Roll 1: " + roll1);

int roll2;
roll2 = int( random(1, 7) );
println("Roll 2: " + roll2);
if ( roll1 == 6)
{
println("You won!");
}
else
{
println("Sorry, you lost.");
}
```

Now, when we run this program, the rolls of two dice are output to the console:

```
Roll 1: 5
Roll 2: 4
```

Next, suppose we would like the player to win if the rolls of both dice are 6. For this, we can use two conditions joined by a logical AND operation:

```
(roll1 == 6) && (roll2 == 6)
```

![](img/d1536b76dc9068b304a24b0563beff53_253_0.png)

Thus, our program can be modified to

```
int roll1;
roll1 = int( random(1, 7) );
println("Roll 1: " + roll1);

int roll2;
roll2 = int( random(1, 7) );
println("Roll 2: " + roll2);

if ( (roll1 == 6) && (roll2 == 6) )
{
println("You won!");
}
else
{
println("Sorry, you lost.");
}
```

When we run the program and neither of the dice is a 6, the player loses. For example,

![](img/d1536b76dc9068b304a24b0563beff53_254_0.png)

```
Roll 1: 5
Roll 2: 4
Sorry, you lost.
```

When we run the program and only one of the dice is a 6, the player loses. Examples

![](img/d1536b76dc9068b304a24b0563beff53_254_1.png)

```
Roll 1: 2
Roll 2: 6
Sorry, you lost.
```

![](img/d1536b76dc9068b304a24b0563beff53_254_2.png)

```
Roll 1: 6
Roll 2: 3
Sorry, you lost.
```

However, when both dice are 6, the player wins:

![](img/d1536b76dc9068b304a24b0563beff53_254_3.png)

```
Roll 1: 6
Roll 2: 6
You won!
```

In a logical AND (&&) operation, both conditions must be true in order for the overall compound Boolean expression to be true.

Save the RollDouble program. We will return to it later in this chapter.

## Using Logical OR (||): Rolling a Die

We can also create a compound Boolean expression by joining two conditions together using the logical OR operation represented by the "||" operator. When we do this, we require that at least one of the two conditions must be true. Let's work through an example of a logical OR operation. Return to the Roll program. Select File > Save As and save this program as RollOneOrSix.

![](img/d1536b76dc9068b304a24b0563beff53_254_4.png)

This program simulates the roll of a single die. Currently, the player wins only when a 6 is rolled. However, what if we wish to have the player win if a 1 or a 6 is rolled?

![](img/d1536b76dc9068b304a24b0563beff53_254_5.png)

For this, we can write the following:

```
int roll;
roll = int( random(1, 7) );
println("Roll: " + roll);

if ( (roll == 1) || (roll == 6) )
{
  println("You won!");
}
else
{
  println("Sorry, you lost.");
}
```

Now, the player wins if a 1 is rolled:

![](img/d1536b76dc9068b304a24b0563beff53_255_0.png)

Roll: 1
You won!

But the player also wins if a 6 is rolled:

![](img/d1536b76dc9068b304a24b0563beff53_255_1.png)

Roll: 6
You won!

Otherwise, the player loses, for example,

![](img/d1536b76dc9068b304a24b0563beff53_255_2.png)

Roll: 5
Sorry, you lost.

Save and close this RollOneOrSix program. We will return to it later in this chapter.

## Logical OR (||) Example: Rolling Two Dice

Here's another example of using a logical OR operation. Return to the RollDouble program. Select File > Save As and save this program as Roll1Six.

![](img/d1536b76dc9068b304a24b0563beff53_255_3.png)

In the current version of this program, a player wins only if both dice rolls are 6:

![](img/d1536b76dc9068b304a24b0563beff53_255_4.png)

```
int roll1;
roll1 = int( random(1, 7) );
println("Roll 1: " + roll1);

int roll2;
roll2 = int( random(1, 7) );
println("Roll 2: " + roll2);
if ( (roll1 == 6) && (roll2 == 6) )
  println("You won!");
else
{
  println("Sorry, you lost.");
}
```

Suppose that we would instead like to have the player win if a 6 is rolled on either of the two dice.

![](img/d1536b76dc9068b304a24b0563beff53_256_0.png)

For this, we can join the two conditions with a logical OR (||):

```
int roll1;
roll1 = int( random(1, 7) );
println("Roll 1: " + roll1);

int roll2;
roll2 = int( random(1, 7) );
println("Roll 2: " + roll2);
if ( (roll1 == 6) || (roll2 == 6) )
  println("You won!");
else
{
  println("Sorry, you lost.");
}
```

Now, when we run the program and neither of the dice is a 6, the player loses. For example,

![](img/d1536b76dc9068b304a24b0563beff53_256_1.png)

```
Roll 1: 5
Roll 2: 4
Sorry, you lost.
```
