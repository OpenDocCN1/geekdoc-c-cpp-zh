![](bbox=[0.03, 0.02, 0.33, 0.35])

Now, to move from one page to another you just need to use a sub-routine block, for instance: Walk to house

```
Walk to house
```

Chrissie now walks off to the right of the current page, the backdrop is changed to 'house' and Chrissie walks on from the left. Do you think that this makes the code easier to read?

+   2 It may not be obvious at first, but the road section has a random element. Each time you read the story, the piece of road will be different, and will feature a different vehicle. The random element code looks like this:

```
Walk to join road pick random 1 to 4
broadcast join Car pick random 1 to 5
```

+   3 There are four 'street' backdrops called road1 to road4. The block randomly chooses one of them by picking a number from 1 to 4 and adding it to the end of the word 'road'. The same happens with the word 'car', adding a random number from 1 to 5, to make a name that we broadcast.

![](bbox=[0.71, 0.56, 0.99, 0.7])

# Waiting for the call

Broadcasting is a way to send a message from one sprite to another. As Chrissie walks along the road, the code broadcasts a message to pick a random car to drive by.

![](bbox=[0.47, 0.7, 0.99, 0.97])