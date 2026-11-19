+   5. The following is a function called the Ackermann function, which is significant in theoretical Computer Science. Put this into Scala and play with it a bit.

```
f(0,n) = n + 1
f(m + 1,0) = f(m,1)
f(m + 1,n + 1) = f(m,f(m + 1,n))
```

+   6. Write a recursive function that will build the power-set of a List. The power-set is the set of all subsets of a given set. The fact that it is a set means that we do not care about order, unlike with permutations. For example, the power set of List(1,2,3) is List(Nil, List(1), List(2), List(3), List(1,2), List(1,3), List(2,3), List(1,2,3))

+   7. Write a recursive function that builds combinations of a List instead of permutations. The caller should be able to specify how many elements are desired in the combination. (Hint: All combinations of all sizes are part of the power-set.)

# 15.8.3 Projects

+   1. If you have been doing the ray-tracing and graphics options, this project continues with that. Ray tracers can implement both reflections and transparency using recursion. If you have a function that tells you what color to draw for a particular ray, you can do reflection by recursively calling that function with the reflected ray and combining that color with the color of the reflecting surface. How much of each goes into the color depends on the fractional reflectivity of the object.
+   
+   For this project you will give your objects colors, but you still will not worry about lighting. So when a ray hits an object, it gets the full color of that object unless the object is reflective. If it has reflectivity R then it gets the full color of that object unless the object is reflective. If it has reflectivity R then it gets (1 - R) of the color of that object and R of the color from the reflected ray. To add colors you need to be able to build your own colors and get the components out of colors. The java.awt.Color class has methods called getRed, getGreen, and getBlue that return the amount of each primary in a color. The values are Ints in the range of 0-255 inclusive. You can also make a new Color object by calling new Color(red:Int,green:Int,blue:Int). The values passed in must be in the same range or you will get an error.
+   
+   To calculate reflection, you need the unit-normal vector for the surface you are reflecting off of. For a plane this is easy as the normal is the same everywhere. For a sphere, this is the vector from the center to the point of intersection. In both cases, you want it normalized. If you have that, the direction of the reflected ray is given by

```
\vec{r}_{reflected} = \vec{r} - 2 (\vec{r} \cdot \vec{n}) \vec{n}
```

+   where \vec{r} is the direction of the incoming ray and \vec{n} is the unit normal. The unit normal will also be significant for calculating lighting in a later project.

+   2. For this project you will write a program that solves 9x9 Sudoku puzzles. It will do this through a recursive function.
+   
+   The input will be nine lines of text, each with nine characters on it. The characters will either be a space or a single digit number. You should output a board with all the blanks filled in and put spaces between the numbers to keep it readable. It turns out that most puzzles have more than one solution. You only need to provide one.