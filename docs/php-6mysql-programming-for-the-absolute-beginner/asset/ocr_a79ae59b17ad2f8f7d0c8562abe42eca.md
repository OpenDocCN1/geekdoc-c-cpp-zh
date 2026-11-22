```
</p>
HERE;
?>
<p>
Refresh this page in the browser to roll another die.
</p>
</body>
</html>
```

The rand() function generates a random number between 1 and 6 (including the values 1 and 6) and stores the resulting value in the $roll variable. The rand function expects two parameters: The first value is the lowest number and the second value represents the highest number.

Since I want to replicate an ordinary six-sided die, I told the rand() function to return a value between 1 and 6. Since I knew that rand() would return a value, I assigned that resulting value to the variable $roll. By the time the following line has finished executing, the $roll variable has a random value in it:

```
$roll = rand(1,6);
```

The lowest possible value is 1, the highest possible value is 6, and the value will not have a decimal part. (In other words, it will never be 1.5.)

![](bbox=[0.08, 0.68, 0.18, 0.73])

If you're coming from another programming language, you might be surprised at the way random numbers are generated in PHP. Most languages allow you to create a random floating-point value between 0 and 1, and then require you to transform that value to whatever range you want. PHP allows—in fact, requires—you to create random integers within a range, which is usually what you want anyway. If you really want a value between 0 and 1, you can generate a random number between 0 and 1,000 and then divide that value by 1,000.

# Printing a Corresponding Image

Notice the sneaky way I used variable interpolation in the preceding code. I carefully named my first image die1.jpg, the second die2.jpg, and so on. When I was ready to print an image to the screen, I used an ordinary HTML image tag with the source set to die$roll.jpg. If $roll is 3, the image shows die3.jpg.