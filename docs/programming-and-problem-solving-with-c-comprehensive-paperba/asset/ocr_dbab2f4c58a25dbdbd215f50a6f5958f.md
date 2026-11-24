# Problem-Solving Case Study

Here is the output:

![](bbox=[0.17, 0.15, 0.94, 0.51])

Now that you have written the program, you call the president of the consulting firm and fax her the results. After studying the results, she is silent for a moment. “Oh. Right. I’m sorry,” she says. “But I told you to keep track of the wrong value. We’re not interested in the lowest value, but in the lowest dip in the readings. You see, the last value is almost always the lowest because it’s the lowest tone, and we know that most rooms respond poorly to bass notes. There’s nothing we can do about that. But the lowest dip in the readings often occurs with a higher tone, and that’s usually a sign of a problem that we can fix. Can you change the program to output the lowest dip?” You confirm that a dip is a reading followed by a higher reading.

Now you have to figure out how to recognize a dip in the readings. You draw some graphs with random squiggles on them and pick out the lowest dips by hand. Then you make up some data sets that would generate the graphs. You find that a dip is usually a series of decreasing values followed by increasing values. But it can also just be a series of equal values followed by greater values. The bottom of a dip is merely the lowest value before values start increasing. You know how to keep track of a lowest value, but how do you tell if it is followed by a greater value?