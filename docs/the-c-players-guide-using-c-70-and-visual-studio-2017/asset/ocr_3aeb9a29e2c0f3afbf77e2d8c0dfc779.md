```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Properties
{
    class Player
    {
        private int score;
    }
}
```

Let's say that you want to be able to have something outside of the class be able to get and set the value of the player's score.

In the last chapter, we learned a way to accomplish this might be by creating a **GetScore** and a **SetScore** method. These two methods can do any special checking that they might need (like ensuring that the score being set isn't negative). This might look like this:

```
public int GetScore()
{
    return score;
}

public void SetScore(int score)
{
    this.score = score;
    if (this.score < 0)
        score = 0;
}
```

But the need for getter and setter methods is extremely common, and making getter and setter methods is a little cumbersome. Plus, using these methods (e.g., `player.SetScore(10);`) is rather wordy.

It is tempting to just make our **score** instance variable `public` instead of `private`. Then you could simply say `player.score = 10`. That would be very convenient, except for one problem: now the instance variable is public, and outsiders can intentionally or accidentally put bad data in there. The **SetScore** method kept the data protected.

C# has a feature that solves all of these issues, creating a clean way to get or set the value of an instance variable without publicly exposing it. This feature is called a _property_.

# Creating Properties

A property is simply an easy way to create get and set methods, while still maintaining a high level of readability. Instead of the two methods that we showed in that last example, we could do this instead:

```
public int Score
{
    get
    {
        return score;
    }
    set
    {
        score = value;
        if (score < 0)
            score = 0;
    }
}
```