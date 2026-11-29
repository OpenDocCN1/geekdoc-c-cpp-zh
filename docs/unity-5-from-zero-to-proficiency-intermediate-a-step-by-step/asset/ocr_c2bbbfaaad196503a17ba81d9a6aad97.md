Now, at this stage, all works well; this being said we could just make a small change; that is, making it possible for the player to shoot repeatedly but without having to press the F key again; in other words, the weapon should fire, as long as the F key is kept pressed (or is down) and that we have sufficient ammos. For this, we just need to change the type of event detected. Instead of using the event GetKeyDown, we will use the event GetKey.

> While the first event (GetKeyDown) is triggered only when the key has been pressed, the second one (GetKey) is triggered as long as the key is being pressed.

Please modify the Update method in your code, for the conditional statement that checks whether the player has pressed the F key as follows:

```
if (Input.GetKey(KeyCode.F))
```

Play the scene and check that you can now fire consecutive shots by just keeping the F key pressed.