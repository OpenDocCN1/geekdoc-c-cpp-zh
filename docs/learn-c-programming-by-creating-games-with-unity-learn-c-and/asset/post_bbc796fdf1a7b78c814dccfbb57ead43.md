
![](img/fb68fc7f519114935722abdf18d4401f_287_0.png)

Figure 8-33: Updating the Build Settings

You can now play the scene (i.e., check that the game starts after you press the START button.

Next, we will be focusing on recording the number of attempts made by the player. So we will create some code that will track how many guesses the player has made, in order to evaluate if the player has reached the maximum number of attempts (to be defined later in this section).

Please save the current scene Ctrl+S or Cmd+.
Open the scene called
Open the script called
Add the following code at the beginning of the class.

```
private int nbAttempts, maxNbAttempts;
```

Add the following code to the Start function:

```
nbAttempts = 0;
maxNbAttempts = 10;
```

Note that the number of attempts has been set to 10 arbitrarily; however, to give a fair chance to the player when long words are to be guessed, the variable maxNbAttempts should be set to be at least the length of the word to be guessed. For this purpose, you could, if you wished, modify the method called to include the following line (new code highlighted in bold):

```
lengthOfWordToGuess = wordToGuess.Length;
wordToGuess = wordToGuess.ToUpper();
maxNbAttempts = wordToGuess.Length * 2;
```

In the previous code, we set the number of attempts to be twice the length of the word to be guessed; if you want to modify the difficulty level, you can change this factor from 2 to 1 or 3.

Please add the following code to the function checkKeyboard2 (new code in bold):

```
if (letterPressedAsInt >= 97 && letterPressedAsInt <= 122)
{
    nbAttempts++;
    UpdateNbAttempts();
}
```

In the previous code, we increase the value of the variable and we then refresh the user interface by calling the function that we will define in the next paragraph.

Please create the new function UpdateNbAttempts as follows:

```
void UpdateNbAttempts()
{
    GameObject.Find("nbAttempts").GetComponent<Text>().text = nbAttempts + "/" + maxNbAttempts;
}
```

In the previous code, we update the text of the Text UI object nbAttempts (that we will create in the next section) so that it displays the number of attempts made by the player.

Please add the following line to the Start function.

```
UpdateNbAttempts();
```

Please save your script, and check that it is error-free.

Finally, we just need to create a UI Text object called nbAttempts where the number of attempts will be displayed.

Please create a new UI Text component via UI > Text and rename it. Change its color, change its font-size, empty its text, and, using the Move tool, place this object in the top-left corner of the white rectangle that defines the viewable area for the player, as described on the next figure.

![](img/fb68fc7f519114935722abdf18d4401f_289_0.png)

Figure 8-34: Modifying the user interface

Once this is done, you can test the scene and check that the user interface is updated every time you make a guess (i.e., when you press a letter on the keyboard).

![](img/fb68fc7f519114935722abdf18d4401f_290_0.png)

Figure 8-35: Displaying the number of attempts

Next, we will update the score. So the process will be similar to what we have done previously, as we will:

- Create a UI Text object that will display the
- Increase the score whenever a letter has been found.
- Update the text of the corresponding UI Text object.

So let's get started:

Open the scene called

Using the Hierarchy window, please duplicate the object called nbAttempts and rename the duplicate. Move this object to the top-right corner of the screen.

![](img/fb68fc7f519114935722abdf18d4401f_291_0.png)

Figure 8-36: Displaying the score

Once this is done, we can update our script:

Please open the script called
Add this code at the beginning of the class.

```
int score = 0;
```

Add the following function just before the end of the class (before the last closing curly bracket) so that we can update the score onscreen.

```
void UpdateScore()
{
    GameObject.Find("scoreUI").GetComponent<Text>().text = "Score:" + score;
}
```

Add the following code to the Start function.

```
UpdateScore();
```

Modify the function checkKeyboard2 as follows (new code in bold):

```
if (lettersToGuess[i] == letterPressed)
{
    lettersGuessed[i] = true;
    GameObject.Find("letter" + (i + 1)).GetComponent<Text>().text = letterPressed.ToString();
    score = PlayerPrefs.GetInt("score");
    score++;
    PlayerPrefs.SetInt("score", score);
    UpdateScore();
}
```

In the previous code, we just increase the score by one every time the player has guessed a letter correctly; the score accessed from PlayerPrefs is increased by one then saved in PlayerPrefs and the interface is then updated accordingly through the function.

Please save your code, and check that it is error-free. As you play the scene the score should be displayed in the top-right corner, as illustrated in the next figure.

![](img/fb68fc7f519114935722abdf18d4401f_292_0.png)

Figure 8-37: Displaying the score

Last but not least, we will modify the script called ManageButtons so that the score is only initialized in the splash-screen.

Please open the script
Modify the Start function as follows (new code in bold):

```
void Start()
{
    if (SceneManager.GetActiveScene().name == "wordGameStart")
    {
        PlayerPrefs.SetInt("score", 0);
    }
}
```

In the previous code, the score is initialized only if we are in the scene called wordGameStart (i.e., the splash-screen).

Now, the last thing we need to do is to check whether the player has guessed the word using less than the maximum number of attempts allowed; if this is the case, a win scene will be displayed; otherwise, if the player has failed to guess the word within the maximum number of attempts allowed, a scene called lose will be displayed instead. So first, we will create these two scenes (i.e., win and lose).

Please duplicate the scene called in the Project view, select the scene called and press Ctrl+D. This will create a duplicate. Please rename the duplicate. Open this scene (i.e., Select the object called Text in the

![](img/fb68fc7f519114935722abdf18d4401f_293_0.png)

Figure 8-38: Changing the label of the button

Using the Inspector for the component called, change the attribute text to RESTART.

![](img/fb68fc7f519114935722abdf18d4401f_294_0.png)

Figure 8-39: Changing the label of the button

If you wish, you can also add a UI Text object with the text as follows.

Create a new UI Text object and rename it. Using the Inspector, change this object's width to 600 and its height to. Align its text so that it is centered vertically and horizontally, using the section called Paragraph in the component called. Change the font-size to. Change the font-color to. Center the text both horizontally and vertically.

Please make sure that there is no overlap between the UI Text object and the button, otherwise clicks on the button may not be detected.

Change the text to.

The scene should look like the next figure.

![](img/fb68fc7f519114935722abdf18d4401f_295_0.png)

Figure 8-40: Displaying the game-over screen

You can now save the scene. Now that the scene called wordGameEnd has been created, we can modify the code used in the game scene so that the wordGameEnd scene is loaded when the number of guesses is more than the maximum allowed.

Please save the current scene (i.e., press Ctrl+S). Open the scene. Open the script called. Add the following code at the beginning of the class.

```
using UnityEngine.SceneManagement;
```

Add the following code to the function checkKeyboard2 (new code in bold).

```
if (letterPressedAsInt >= 97 && letterPressedAsInt <= 122)
{
    nbAttempts++;
    UpdateNbAttempts();
    if (nbAttempts > maxNbAttempts)
    {
        SceneManager.LoadScene("wordGameEnd");
    }
}
```

In the previous code, we check whether we have reached the maximum number of attempts; in this case, the scene called wordGameEnd is loaded.

Please save your script and check that it is error-free.

We can now add the scene wordGameEnd to the Build Settings (i.e., select File > Build as we have done for the other scenes.

![](img/fb68fc7f519114935722abdf18d4401f_296_0.png)

Figure 8-41: Adding a Scene to the Build Settings

Once this is done, you can play the scene; as you reach the maximum number of attempts, the scene wordGameEnd should be displayed.

Next, we will create code that will assess whether the player has managed to guess all the letters in the word. For this purpose, we will do the following:
