```
}

frameCount += 1;
if (p_CurrentTime > frameTimer + 1000)
{
    frameTimer = p_CurrentTime;
    frameRate = frameCount;
    frameCount = 0;
}

//free memory and shut down
Game_End();
Application.Exit();
}
```

Calling the Shutdown() function from anywhere in the program causes it to end. No other code is needed besides setting p_gameOver to true, because that variable controls the real-time game loop, and when that ends, then two things will happen: 1) Game_End() is called, allowing the gameplay code to clean up; 2) Application.Exit() is called, which closes the program.

```
public void Shutdown()
{
    p_gameOver = true;
}
```

# Gameplay Functions

We're continuing to work on the Form1.cs source code file, now moving into the gameplay methods. I call them by that name because the Main() method and everything else might be thought of as the game engine code, and now we're dealing with just gameplay code (that is, code that directly interacts with the player). While the engine code seldom changes, the gameplay code changes frequently and certainly will be different from one game to the next. There is no rule that we must use these particular method names—you are welcome to change them if you wish.

+   1. The first method to run is Game_Init(), and this is where you can load game assets.