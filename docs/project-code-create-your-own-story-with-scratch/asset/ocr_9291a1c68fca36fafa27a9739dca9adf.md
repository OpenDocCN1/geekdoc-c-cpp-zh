# # PROJECT PAGE: DECIDING THE STORY'S PATH

Probably the best thing about creating a story on a computer is that you can make it interactive. That means what happens in the story can be changed by the reader. A story could have many different endings depending on the options chosen as you read it.

Open Story 4a in Scratch. Click the green flag to start the story. In the text you will be asked questions. Press the '1' or '2' key on your keyboard to select your answer. Keep selecting answers until the end of the story. Did you save Princess Ruby? Try running the story again and choose different options.

Creating this story involved a lot of code, but the most important bit is the sub-routine called 'Question'. This allows us to interact with the story. Click on the Ruby sprite's code. You can see that the 'Question' sub-routine waits for the story to be told by the different backdrops with the text on them. Then it asks the user the question 'what should I do?' The user presses key '1' or '2'.

![](bbox=[0.0, 0.73, 0.45, 1.0])

```
```
define Question backdrop1 backdrop2
say What should I do?
wait until key any pressed?
```
```