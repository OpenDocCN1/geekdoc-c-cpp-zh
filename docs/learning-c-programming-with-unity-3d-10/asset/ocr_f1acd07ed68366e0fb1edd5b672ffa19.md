However, this makes the camera move up and down a lot more than what we might want. We could reduce the amount of movement the mouseY has by multiplying it by a small value.

```
transform.eulerAngles = new Vector3(mouseY * 0.1f, 0, 0);
```

However, this doesn't have the right effect either. With this, we're limited by the size of our monitor. When the mouse gets to the top of the monitor, we're stuck and can't look up or down any further than our monitor lets us. Perhaps we've got the wrong data!

# 5.6.1 Input Manager

Where is Input coming in from anyway?

![](bbox=[0.29, 0.326, 0.71, 0.726])

Hunting around in the Unity 3D editor, we find the Input manager at following menu path: Edit → Project Settings → Input; with this selected, we get an update in the Inspector panel. This shows us some interesting bits of information.