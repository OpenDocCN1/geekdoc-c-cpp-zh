```
public int Health { get; private set; }
public Point Location { get; private set; } = new Point(0, 0);
public void TakeDamage(int amount)
{
    Health -= amount;
    if (Health <= 0)
        ShipExploded(Location);
}
```

With this, an observer would subscribe using a method with a **Point** parameter. It then
use that parameter in deciding how to respond.

```
public class SoundEffectManager
{
    private void OnShipExploded(Point location) =>
        PlaySound("Explosion", CalculateVolume(location));
    public SoundEffectManager(Ship ship)
    {
        ship.ShipExploded += OnShipExploded;
    }
    public void PlaySound(string name, float volume) { ... }
    private float CalculateVolume(Point location) { ... }
    // ...
}
```

# Null Events

An event may be null if nothing has subscribed to it. Our earlier examples have ignored this
possibility, which is dangerous. We should either check to see if the event is null or ensure that
it isn't ever null by always giving it at least one event handler. The first option is more common
and can be done by simply checking for null before raising the event:

```
if (Health <= 0)
    ShipExploded?.Invoke();
```

The second option is tricky: ensure the event always has at least one handler. We rarely know
of a valid handler when the object is created. That comes later. If we want to ensure the event
is never null, we'll need to add a dummy do-nothing handler. You could imagine making a
private **DoNothing** method within the class, but that's not very elegant. The more common
alternative is to use a lambda expression—the topic of Level 38. I'll show you that here, even
though it won't make sense yet:

```
public event Action ShipExploded = () => {}; // Uses lambdas from Level 38.
```

This initializer ensures **ShipExploded** will not be null, and we can change the event's type
from **Action?** to **Action**. It comes with a cost: this empty method will run every time the
event is raised.

In my experience, more people will just allow the event to be null and then check for null when
raising the event. But this second approach still comes up.