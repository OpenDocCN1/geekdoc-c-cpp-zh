# Bouncing Ball with Sound!

+   1. Open Example 9-11, the bouncing ball example. We will play one sound when the ball bounces and another sound when the ball leaves the bottom of the panel. In the **LearnVCS/VCS Code/Class 9/Example 9-12** is a bouncing sound (`bong.wav`) and a miss sound (`missed.wav`). Copy these files to the application's Bin/Debug folder (you may have to create the folder first). Also copy the `ball.gif` file (the bouncing ball) to the same folder.

+   2. Add this line at the top of the code window with the other `using` statements: `using System.Media;`

+   3. Add these variables to the form level declarations: `SoundPlayer missSound; SoundPlayer bounceSound;`

+   4. Modify the `frmBall_Load` procedure to create the sound variables (new code is shaded): `private void frmBall_Load(object sender, EventArgs e)`

```
{
    // initialize variables - set up graphics objects
    ballY = 0;
    ballDir = 1;
    myDisplay = pnlDisplay.CreateGraphics();
    myBall = Image.FromFile(Application.StartupPath + "\\ball.gif"); myPaddle = new Rectangle(paddleX, pnlDisplay.Height - 20, ballSize, 10); pnlDisplay_Paint(null, null);
    bounceSound = new SoundPlayer(Application.StartupPath + "\\bong.wav"); missSound = new SoundPlayer(Application.StartupPath + "\\missed.wav");
}
```

+   5. Add code to the `timBall_Tick` procedure to play the ‘bounce’ and ‘missed’ sounds when needed (added code is shaded): `private void timBall_Tick(object sender, EventArgs e)`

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
```