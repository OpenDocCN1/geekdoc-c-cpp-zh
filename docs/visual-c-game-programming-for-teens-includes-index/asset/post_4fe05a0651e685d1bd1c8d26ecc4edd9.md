
```csharp
dragon.Image = game.LoadBitmap("dragonflying.png");
dragon.Size = new Size(128, 128);
dragon.Columns = 8;
dragon.TotalFrames = 64;
dragon.AnimationRate = 20;
dragon.Position = new PointF(300, 130);
dragon.Velocity = new PointF(-4.0f, 0);

//load the skeleton
skeleton = new Sprite(ref game);
skeleton.Image = game.LoadBitmap("skeleton_walk.png");
skeleton.Size = new Size(96, 96);
skeleton.Columns = 9;
skeleton.TotalFrames = 72;
skeleton.Position = new PointF(400, 190);
skeleton.Velocity = new PointF(5.0f, 0);
skeleton.AnimationRate = 30;

return true;
}
```

```csharp
public void Game_Update(int time)
{
if (arrow.Alive)
{
//see if arrow hit spider
if (arrow.IsColliding(ref spider))
{
arrow.Alive = false;
score++;
spider.X = 800;
}

//see if arrow hit dragon
if (arrow.IsColliding(ref dragon))
{
arrow.Alive = false;
score++;
dragon.X = 800;
}
}

//see if arrow hit zombie
if (arrow.IsColliding(ref zombie))
{
    arrow.Alive = false;
    score++;
    zombie.X = 800;
}

//see if arrow hit skeleton
if (arrow.IsColliding(ref skeleton))
{
    arrow.Alive = false;
    score++;
    skeleton.X = 800;
}
}
```

```csharp
public void Game_Draw()
{
    int row = 0;

    //draw background
    game.DrawBitmap(ref grass, 0, 0, 800, 600);

    //draw the arrow
    if (arrow.Alive)
    {
        arrow.Y += arrow.Velocity.Y;
        if (arrow.Y < -32)
            arrow.Alive = false;
        arrow.Draw();
    }

    //draw the archer
    archer.Animate(10, 19);
    if (archer.CurrentFrame == 19)
    {
        archer.AnimateDirection = Sprite.AnimateDir.NONE;
    }

archer.CurrentFrame = 10;
arrow.Alive = true;
arrow.Position = new PointF(
archer.X + 32, archer.Y);
}
archer.Draw();

//draw the zombie
zombie.X += zombie.Velocity.X;
if (zombie.X < -96) zombie.X = 800;
row = 6;
zombie.Animate(row * 8 + 1, row * 8 + 7);
zombie.Draw();

//draw the spider
spider.X += spider.Velocity.X;
if (spider.X > 800) spider.X = -96;
row = 2;
spider.Animate(row * 8 + 1, row * 8 + 7);
spider.Draw();

//draw the skeleton
skeleton.X += skeleton.Velocity.X;
if (skeleton.X > 800) skeleton.X = -96;
row = 2;
skeleton.Animate(row * 9 + 1, row * 9 + 8);
skeleton.Draw();

//draw the dragon
dragon.X += dragon.Velocity.X;
if (dragon.X < -128) dragon.X = 800;
row = 6;
dragon.Animate(row * 8 + 1, row * 8 + 7);
dragon.Draw();

game.Print(0, 0, "SCORE " + score.ToString());
}
```

```csharp
public void Game_End()
{
dragon.Image.Dispose();
dragon = null;
archer.Image.Dispose();
archer = null;
spider.Image.Dispose();
spider = null;
zombie.Image.Dispose();
zombie = null;
grass = null;
}
```

```csharp
public void Game_KeyPressed(System.Windows.Forms.Keys key)
{
switch (key)
{
case Keys.Escape: Shutdown(); break;
case Keys.Space:
if (arrow.Alive)
{
archer.AnimateDirection = Sprite.AnimateDir.FORWARD;
archer.CurrentFrame = 10;
}
break;
case Keys.Right: break;
case Keys.Down: break;
case Keys.Left: break;
}
}
```

```csharp
public void Shutdown()
{
p_gameOver = true;
}
```

```csharp
/*
* real time game loop
*/
public void Main()
{
Form form = (Form)this;

game = new Game(ref form, 800, 600);
Game_Init();
while (!p_gameOver)
{
    p_currentTime = Environment.TickCount;
    Game_Update(p_currentTime - p_startTime);
    if (p_currentTime > p_startTime + 16)
    {
        p_startTime = p_currentTime;
        Game_Draw();
        Application.DoEvents();
        game.Update();
    }
    frameCount += 1;
    if (p_currentTime > frameTimer + 1000)
    {
        frameTimer = p_currentTime;
        frameRate = frameCount;
        frameCount = 0;
    }
}
// free memory and shut down
Game_End();
Application.Exit();
}
}
}
```

## LEVEL UP!

That's about all there is to sprite collision detection at this point. You learned about the basic collision between two sprites—or more accurately, between two rectangles—using the Rectangle.IntersectsWith() method, encapsulated in the Sprite class within the method called IsColliding(), which simplifies the collision code in which you would otherwise have to write yourself. We will be using another form of collision detection later on when we are working with the dungeon levels, made up of a tile map, in which certain areas in the world will be impassible based on the tile values.

## CHAPTER 5

## PLAYING SOUND EFFECTS AND MUSIC

In years past, programming sound and music for games was an enormous task. Custom sound code was usually too difficult to write due to the conflicting standards among the various sound cards in the industry. Today, that is no longer a problem. Now a single, dominant hardware maker sets the PC audio standard and a single, dominant sound library sets the software standard. While some may argue the point, I believe that Creative Labs had the sound card market wrapped up with their Sound Blaster line of products, but today most motherboards include very capable audio hardware. This chapter is a quick jaunt through the basic audio features of Visual C#, with an example program to show how to play sound effects and music files in Visual C#, including the versatile MP3 format.

Here's what we'll cover in this chapter:

- Playing wave files
- Playing wave resources
- Referencing the Media Player
- Playing MP3 and MIDI files

### PROGRAMMING AUDIO

Audio is always a fun subject to explore because sound effects and music can influence our emotions so dramatically. Could you imagine playing a game like Halo: Reach without audio? It would be a different experience entirely! What is a game without sound? Little more than a graphics demo, all but unplayable in my opinion (unless you’re playing late at night and don’t want anyone to know!). Sound is absolutely essential for the success of any game, in both the professional and indie market.

Even the simplest games need some form of background music, or it is difficult for the player to remain interested. Remember this important rule of game development: Any game without sound and music is just a technology demo. It is absolutely essential that you spend some of your development time on a game working on the music and sound effects. In fact, it is probably a good idea to do so during development. As the game takes shape, so should the sounds and music. Background music should reflect what is going on in the game and can even be used to invoke the emotions of the player. Consider a scene in which a beloved game character dies. Upbeat music would spoil the mood, whereas dark and menacing background music would engender feelings of remorse and sorrow (and perhaps even anger).

Keep this in mind when working on sections of a game and try to have a different background sequence for different circumstances. Victory should be rewarded with upbeat music, while menacing or dangerous situations should be accompanied by low-beat, low-tempo songs that reinforce the natural emotions that arise in such a circumstance. Later in this chapter, under the heading, “Using Windows Media Player,” I’ll show you how to use Windows Media Player to play an MP3 file in your game projects.

Ambient sound is a term that I borrowed from ambient light, which you might already understand. Just look at a light bulb in a light fixture on the ceiling. The light emitted by the bulb pretty much fills the room (unless you are in a very large room). When light permeates a room, it is said to be ambient; that is, the light does not seem to have a source. Contrast this idea with directional light and you get the idea behind ambient sound. Ambient sound refers to sound that appears to have no direction or source. Ambient sound is emitted by speakers uniformly, without any positional effects. This is the most common type of sound generated by most games (at least most older games—the tendency with modern games is to use positional sound).

### Loading and Playing Audio Files

We can load and play a wave file using the class called System.Media.SoundPlayer. This class has limited features but gets the job done for simple sound effects needs. First, we create an object:

```
System.Media.SoundPlayer audio;
```

By adding System.Media to the using list, we can refer to just SoundPlayer:

```
audio = new SoundPlayer();
```

There are two overloads of the SoundPlayer() constructor, one to specify the audio file and another to specify a System.IO.Stream for loading the file. So, one way to load an audio clip is to pass the filename to the constructor:

```
audio = new SoundPlayer("sound.wav");
```

An option is to just use the default constructor and instead load the audio file manually. The SoundPlayer.SoundLocation property is used to specify the filename. Once set, we can use SoundPlayer.Load() to load the file.

```
audio.SoundLocation = "sound.wav";
```

```
audio.Load();
```

In either case, trapping errors is a good idea since a bad filename will generate an exception. We can write a LoadSoundFile() function to trap errors and return a SoundPlayer object if loading succeeds.

### Hint

> If you have a very large wave file that may take a few seconds to load, use the SoundPlayer.LoadAsync() and SoundPlayer.IsLoadCompleted() methods to find out when loading has finished.

```
public SoundPlayer LoadSoundFile(string filename)
{
    SoundPlayer sound = null;
    try
    {
        sound = new SoundPlayer();
        sound.SoundLocation = filename;
        sound.Load();
    }
    catch (Exception ex)
```
