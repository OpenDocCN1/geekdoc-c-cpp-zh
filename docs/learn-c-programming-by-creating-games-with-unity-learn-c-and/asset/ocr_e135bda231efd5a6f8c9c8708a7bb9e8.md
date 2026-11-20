```
{
SceneManager.LoadScene("infiniteRunner");
}
public void Resume()
{
GameObject.Find("player").GetComponent().Resume();
}
public void Pause()
{
GameObject.Find("player").GetComponent().Pause();
}
public void Exit()
{
Application.Quit ();
}
```

In the previous code:

We define functions that will be called in case the game is started, resumed, stopped, paused or exited.

The function start loads the scene called

The function Resume calls the function Resume that is part of the class

The latter is public; this is the reason why it can be accessed from outside its class.

The function Pause calls the function Pause that is part of the class The latter is public; this is the reason why it can be accessed from outside its class.

The function exit just exits/quits the game.