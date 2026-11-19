
called Gaussian elimination. It turns out that there are many methods of doing this that have different numerical properties. Gaussian elimination is not the best, but it is the simplest to describe and sufficient for our purposes. Gaussian elimination is also exactly what you would do if you were solving this problem on paper so hopefully it will make sense.

What we do in Gaussian elimination is multiply and add together rows in A and y to remove coefficients and turn A into a triangular matrix. We might also have to swap rows at certain times. In fact, we will do that generally to improve numerical stability. To begin with, we want to remove the a term from everything but the first row. We could do this with A as it is, but for numerical reasons it is best if we keep the largest coefficient. You will see other reasons for this when we remove b. So the first thing we do is we note that the largest coefficient of a is 4 and it is in the second row so we swap the first and second rows. Note that we swap them in both A and y. This gives the following values.

```
A =
| 4 | 0 | -1 |
|---|---|---|
| 1 | 0 | 0 |
| 0 | 2 | -1 |
```

and

```
y =
| 0 |
|---|
| 1 |
| 2 |
```

Now we eliminate the a terms in the second and third rows by multiplying their values appropriately so that when we subtract them from the top column we do not have anything left. If the a term is already zero in a row we can leave it alone. In this case we will remove the a term from the middle row by multiplying it by 4 and subtracting the top row from it. We will do nothing with the bottom row. This gives the following values.

```
A =
| 4 | 0 | -1 |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 2 | -1 |
```

and

```
y =
| 0 |
|---|
| 4 |
| 2 |
```

Now the top row is set so we look at the smaller nested matrix ignoring the first row and column. We want to eliminate the b coefficients from that. Here it really matters that we swap up the row with the largest coefficient because what is there right now has a zero coefficient and that will cause division by zero if we do not move it. We do the swap and since the last row already has a zero in the b coefficient we will not do anything else. That leaves us with the following values.

```
A =
| 4 | 0 | -1 |
|---|---|---|
| 0 | 2 | -1 |
| 0 | 0 | 1 |
```

and

```
y =
| 0 |
|---|
| 2 |
| 4 |
```

5 The fact that value in both A and y need to be swapped at the same time means that your implementation could represent both A and y in a single Array[Array[Double]] where each inner array stores a row of A followed by the corresponding y value.

This we can solve by working our way up the matrix. The bottom row tells us that c=4. We plug that into the next row and get 2b+4=4 and find b=3. It is easy for us to say that, but we should probably examine how the computer will find these values. For the first one, the computer simply does c=y/(2/(2)) = (2). Then as we move up we have to do some loops to subtract things off before we do the division. In this case b=(y(1)-c*4(1)(2))/A(1)(1). Note that we are always dividing by the component on the diagonal and we subtract off all the terms to the right of the diagonal. Now we are down to our top equation which is a=c/4 so a=1. In the program that will be a=(y(0)-c*4(0)(2)-b*4(0)(1))//A(0)(0). The values of y(0) and A(0)(1) are both zero, but the math in the program will include them and it will not matter.

Your program should take an input just like the earlier project where you type in a chemical equation. It should then print out the same output as in that assignment and follow that with a solution. In this case it would print out "a=1 b=3 c=4 d=1" as the last line of output. There might be some decimal points in there as well. This example was well behaved and gave us integer results. However, our procedure does not guarantee that. If you want an extra challenge you can scale things up so they are all integers.

Make this object-oriented by making an application and having a class that represents a chemical formula. You can add methods to access the information that is calculated using the approach described above.

- 7. It is time to make your map program into a true text adventure game. It does not matter how you do this, but you need to add in a goal to the game and have it inform the player if he/she wins or loses. Most of the original text adventure games had some type of puzzle solving where the items could interact with one another or with rooms in certain ways to make things happen. You probably do not want to go the Role-Playing Game (RPG) route and have equipment, combat, and the like though simple combat might be feasible. You must add a "help" command, which prints out the objective of the game and how to play. This should read and print the content of a file so you do not have to type in the full help in print statements.

- 8. If you did project 1 (p.387) for the ray tracing with recursion and the graphics projects before it, now it is time to add lighting and proper colors and make it so that you have a real image. You will also organize things into an application with objects and classes.

You already have a case class scene that includes spheres, planes, and lights. So far you have not made use of the lights. Each of the geometry objects and lights should have a color attached to it. You need to write a function that takes a ray and the scene and tells you what color to use. If it never hits anything the color should be black. It is recommended that for this you make your own class called DColor that uses Doubles for the red, green, blue, and alpha values. You can put in methods to scale and combine these in meaningful ways. This might include a + method for adding DColors and a * method for scaling when multiplied by a Double.

The reason for using your own DColor class is that you can represent colors with components that go outside the normal 0.0 to 1.0 range when you are doing calculations. You only have to bring things back to that range when you build a normal Color object. That operation makes another good method for the DColor type.

You should also update the existing ray tracer code so that it uses classes for the various components including points/vectors, spheres, planes, lights, etc. The Point and Vect classes in particular can have methods for doing mathematical operations that will make your code much simpler and easier to read. Methods like mag and normalize could also come in handy.

To color a point you need the color of the object that was hit, and the lighting on that point. To get the lighting, send a ray from the point of contact to the light source. If there is any geometry in the way (t value between 0.0 and 1.0), then that point is shadowed and the light does not get to it. If there is not anything in the way, that light contributed to the point. The color should be the component wise product of the colors of the light and the object hit, scaled by the cosine of the angle between the normal and the direction to the light. To find the cosine, keep in mind that cos(theta) = |a| |b| cos(theta). To make this easier, you should probably store the colors of lights and geometry using DColor. This hopefully helps to demonstrate why putting proper methods in the DColor, Point, and Vect will help to make the code easier to write and to read.

If the geometry that is hit is reflective, you do the recursive call to find what it hits and add the resulting colors, scaled by the appropriate fractions, together to get the color value of the incoming ray.

- 9. You can make the scheduling script from project 6 (p.388) into an object-oriented application. To do this, you want to put a body on your Course case class. It is possible that you will leave it as an immutable case class and just add methods to it. The methods should probably include one that takes another Course and determines if the two overlap or not. There might also be methods designed to do specific types of copy operations that you find yourself doing frequently, such as making a copy of a course at a different time or with a different professor.

- The fact that the choice of professor often impacts how much you want to take a course, you could split this off and make a class called Professor that has the name of the Professor and a favorability rating. The Course could then hold a reference to Professor and have a rating that is independent of the professor. A method can be written to give you the combined favorability. This way you can easily copy course options with different professor selections and have that change automatically taken into account.

- You can also build a mutable Schedule class that keeps track of what the user wants in a schedule along with what has been met so far from the courses that have been put inside of the schedule. Put this all in an application and tie it together in a GUI.

- 10. To upgrade the recipe project from 15.5 to be more object-oriented, you will most convert case classes to have methods and possibly make them mutable classes. You will also move the main functionality of the script into an object with a main method.

- In addition to having classes for Pantry, Recipe, and Item, you might want to have a class that keeps track of all the known Item types that have been used in the program. That class should have methods that facilitate looking up items by names or other attributes so that users do not wind up creating duplicates of Item objects.

- 11. The music library script from project 9 (p.389) can be converted to an object-oriented application by filling out the different case classes with methods or turning them into mutable classes.
