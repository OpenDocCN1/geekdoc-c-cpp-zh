
## Example 9-11

## Collision Detection

- 1. In this application, we will add a paddle (a **Rectangle** object) at the bottom of the bouncing ball application built in Example 9-8. If the ball collides with the paddle, we allow it to bounce back up. If it misses the paddle, we let it drop off the bottom of the form. The paddle will be moved to the **left** using the **F** key and to the **right** using the **J** key. These keys were selected because they are in a natural typing position. Open **Example 9-8**.

- 2. First, widen the panel control to give the paddle room to move. My modified form looks like this:

![](img/da3db8c23c9184c7b36b2733f0aad18a_1030_0.png)

- 3. Set the **frmBall KeyPreview** property to **True**.

- 4. Add these variables to the form level declarations: **Rectangle myPaddle**;

```
int paddleX = 100;
```

- 5. Add the shaded code to the **frmBall_Load** method. This creates the paddle rectangle structure: **private void frmBall_Load(object sender, EventArgs e)**

```
{
 // initialize variables - set up graphics objects
ballY = 0;
ballDir = 1;
myDisplay = pnlDisplay.CreateGraphics();
myBall = Image.FromFile(Application.StartupPath + "\\ball.gif");
myPaddle = new Rectangle(paddleX, pnlDisplay.Height - 20, ballSize, 10);
pnlDisplay_Paint(null, null);
}
```

- 6. Modify the **timBall_Tick** method to add checking for a collision between the paddle and the ball (changes are shaded): **private void timBall_Tick(object sender, EventArgs e)**

```
{
    // determine ball position and draw it
    ballY += (int) (ballDir * pnlDisplay.ClientSize.Height / 50); // check for bounce
    if (ballY < 0)
    {
        ballY = 0;
        ballDir = 1;
    }

    else
    { // check for collision with paddle
        if (myRectangle.IntersectsWith(myPaddle))
        {
            ballY = myPaddle.Y - ballSize;
            ballDir = -1;
        }
    }
    // check to see if ball went off bottom - if so, reposition at top if (ballY > pnlDisplay.ClientSize.Height)
    {
        ballY = - ballSize;
    }
    pnlDisplay_Paint(null, null);
}
```

- 7. Add the shaded code to the **pnlDisplay_Paint** method. This draws the paddle: **private void pnlDisplay_Paint(object sender, PaintEventArgs e)**

```
// horizontally center ball in display rectangle
myRectangle = new Rectangle((int) (0.5 * (pnlDisplay.ClientSize.Width - ballSize)), ballY,
ballSize, ballSize); myDisplay.Clear(pnlDisplay.BackColor);
myDisplay.DrawImage(myBall, myRectangle);
```

```
// draw paddle
myDisplay.FillRectangle(Brushes.Red, myPaddle);
```

```
}
```

- 8. Add a **frmBall_KeyDown** method to move the paddle (new code): **private void frmBall_KeyDown(object sender, KeyEventArgs e)**

```
if (e.KeyCode == Keys.F) {
    paddleX -= 5;
}
else if (e.KeyCode == Keys.J) {
    paddleX += 5;
}
myPaddle.X = paddleX;
```

- 9. Save and run the application (saved in Example 9-11 in the LearnVCS\VCS Code\Class 9 folder). Use the keyboard F key to move the paddle to the left and the J key to move it to the right. Make sure it can bounce off the paddle. Make sure it goes off the screen if it misses the paddle (note the code to make it reappear if this happens). Here's a run I made:

## Bouncing Ball

![](img/da3db8c23c9184c7b36b2733f0aad18a_1033_0.png)

Stop

## Playing Sounds

Most games feature sounds that take advantage of stereo sound cards. By using the Visual C# Express SoundPlayer class, we can add such sounds to our projects. This class uses the Visual C# Media namespace, so for any application using sounds, you will need to add this line: `using System.Media;`

at the top of the code window with the other directives.

The SoundPlayer class is used to play one particular type of sound, those represented by wav files (files with wav extensions). Most sounds you hear played in Windows applications are saved as wav files. These are the files formed when you record using one of the many sound recorder programs available. Prior to playing a sound, a SoundPlayer object (mySound) must be declared using the usual statement.

```
SoundPlayer mySound;
```

The object is then constructed using:

```
mySound = new SoundPlayer(SoundFile);
```

where SoundFile is a complete path to the wav file to be played.

A sound is loaded into memory using the Load method of the SoundPlayer class: `mySound.Load();`

This is an optional step that should be done for sounds that will be played often – it allows them to be played quickly.

There are two methods available to play a sound, the Play method and the PlaySync method:

```
mySound.Play();
```

```
mySound.PlaySync();
```

With the Play method, a sound is played asynchronously. This means that execution of code continues as the sound is played. With PlaySync, the sound is played synchronously. In this case, the sound is played to completion, and then code execution continues. With either method, if the sound is not loaded into memory, it will be loaded first. This will slow down your program depending on how big the file is. This is why we preload sounds (using the Load method) that are played often.

It is normal practice to include any sound files an application uses in the same directory as the application executable file (the Bin/Debug folder). This makes them easily accessible (use the Application.StartupPath parameter). As such, when building a deployment package for an application, you must remember to include the sound files in the package. And, you must ensure these files are installed in the proper directory.

## Bouncing Ball with Sound!

- 1. Open Example 9-11, the bouncing ball example. We will play one sound when the ball bounces and another sound when the ball leaves the bottom of the panel. In the **LearnVCS/VCS Code/Class 9/Example 9-12** is a bouncing sound (`bong.wav`) and a miss sound (`missed.wav`). Copy these files to the application's Bin/Debug folder (you may have to create the folder first). Also copy the `ball.gif` file (the bouncing ball) to the same folder.

- 2. Add this line at the top of the code window with the other `using` statements: `using System.Media;`

- 3. Add these variables to the form level declarations: `SoundPlayer missSound; SoundPlayer bounceSound;`

- 4. Modify the **frmBall_Load** procedure to create the sound variables (new code is shaded): **private void frmBall_Load(object sender, EventArgs e)**

```
{
    // initialize variables - set up graphics objects
    ballY = 0;
    ballDir = 1;
    myDisplay = pnlDisplay.CreateGraphics();
    myBall = Image.FromFile(Application.StartupPath + "\\ball.gif");
    myPaddle = new Rectangle(paddleX, pnlDisplay.Height - 20, ballSize, 10);
    pnlDisplay_Paint(null, null);
    bounceSound = new SoundPlayer(Application.StartupPath + "\\bong.wav");
    missSound = new SoundPlayer(Application.StartupPath + "\\missed.wav");
}
```

- 5. Add code to the **timBall_Tick** procedure to play the ‘bounce’ and ‘missed’ sounds when needed (added code is shaded): **private void timBall_Tick(object sender, EventArgs e)**

```
{
    // determine ball position and draw it
    ballY += (int)(ballDir * pnlDisplay.ClientSize.Height / 50); // check for bounce
    if (ballY < 0)
    {
        ballY = 0;
        ballDir = 1;
        bounceSound.Play();
    }
    else
    {
        // check for collision with paddle
        if (myRectangle.IntersectsWith(myPaddle))
        {
            ballY = myPaddle.Y - ballSize;
            ballDir = -1;
            bounceSound.Play();
        }
    }

    // check to see if ball went off bottom - if so, reposition at top if (ballY > pnlDisplay.ClientSize.Height)
    {
        ballY = -ballSize;
        missSound.PlaySync();
    }
    pnlDisplay_Paint(null, null);
}
```

The bounce sound is played asynchronously, while the miss sound is played synchronously.

- 6. Save the application and run it (saved in Example 9-12 in the LearnVCS\VCS Code\Class 9 folder). Each time the ball bounces, you should hear a honk! When it misses the paddle and falls off the bottom, you hear another sound.
