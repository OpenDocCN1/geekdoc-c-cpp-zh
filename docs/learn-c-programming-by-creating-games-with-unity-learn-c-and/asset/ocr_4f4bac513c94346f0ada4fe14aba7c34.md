```
GameObject.Find ("nbAttempts").GetComponent ().text = nbAttempts
+ "/" + maxNbAttempts;
}
```

In the previous code, we update the text of the Text UI object
nbAttempts (that we will create in the next section) so that it displays the
number of attempts made by the player.

Please add the following line to the Start function.

```
UpdateNbAttempts();
```

Please save your script, and check that it is error-free.

Finally, we just need to create a UI Text object called nbAttempts
where the number of attempts will be displayed.

Please create a new UI Text component | UI | and rename it
Change its color to change its font-size to empty its text, and, using the
Move tool, place this object in the top-left corner of the white rectangle
that defines the viewable area for the player, as described on the next
figure.

![](bbox=[0.12, 0.74, 0.49, 0.88])

Figure 8-34: Modifying the user interface