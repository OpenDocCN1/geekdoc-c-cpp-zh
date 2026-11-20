Next, we will need to modify the script called ControlPlayer to include the function Pause and

Please open the script called
Add this code at the beginning of the class:

```
GameObject btPause, btExit, btResume, gamePausedTxt;
public bool paused;
```

In the previous code, we define placeholders that will be linked to the corresponding buttons (i.e., start, resume, exit, etc.).

Modify the Start function as follows (new code in bold):

```
void Start ()
{
paused = false;
initialPosition = transform.position;
gamePausedTxt = GameObject.Find ("gamePaused");
btResume = GameObject.Find ("resumeBt");
btExit = GameObject.Find ("exitBt");
btPause = GameObject.Find ("pauseBt");
DisplayPauseButtons (false);
}
```

In the previous code:

We state that the game is not paused yet.
We initialize the objects created earlier and link them up to the corresponding buttons.