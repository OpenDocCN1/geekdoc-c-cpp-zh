```
private void PickColor()
{
    float r = Random.Range(0f, 1f);
    float b = Random.Range(0f, 1f);
    float g = Random.Range(0f, 1f);
    NextColor = new Color(r, g, b);
    ColorTime = Time.time + 3;
}
```

This is called once the state decides it's time to pick a color, then the finite state changes to a color changing state where we use `ChangeColor()` function to smoothly change from the previous color to the next color:

```
private void ChangeColor()
{
    MyColor = Color.Lerp(MyColor, NextColor, Time.deltaTime);
    MyMaterial.color = MyColor;
}
```

After the color blend has finished we set a moment of time to admire the selected color in an idle state called Waiting:

```
private void ColorChanged()
{
    ColorTime = Time.time + 1;
}
```

The states can be seen updated in the `Update()` function with a switch statement:

```
switch (MyState)
{
    // Hold onto color here for a second
    // then pick a color
    case WaitingStates.Waiting:
        if(Time.time > ColorTime)
        {
            Debug.Log("Finished Waiting...");
            MyState = ChangingStates.PickingColor;
        }
        break;
    // pick a random color, then go to changing color.
    case ChangingStates.PickingColor:
        PickColor();
        Debug.Log("Color Picked...");
        MyState = ChangingStates.ChangingColor;
        break;
    // allow some time to lerp between colors
    case ChangingStates.ChangingColor:
        ChangeColor();
        if(Time.time > ColorTime)
        {
            Debug.Log("Color Changed...");
            MyState = ChangingStates.ColorChanged;
        }
        break;
    // finish color change
    case ChangingStates.ColorChanged:
        Debug.Log("Finished Color Change...");
        MyState = ChangingStates.Waiting;
        break;
    default:
        break;
}
```