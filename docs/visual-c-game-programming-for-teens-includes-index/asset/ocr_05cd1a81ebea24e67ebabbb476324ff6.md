![](bbox=[0.11, 0.1, 0.78, 0.53])

Figure 13.5 Setting the gold and drop items in the character editor.

Here is the new code in the updated Character class (note changes in bold):

```
public class Character
{
    public enum AnimationStates
    {
        Walking = 0,
        Attacking = 1,
        Dying = 2,
        Dead = 3,
        Standing = 4
    }

    private Game p_game;
```