![](bbox=[0.186, 0.088, 0.814, 0.346])

Okay, looks like everything is working as we might have expected. We should take out the numbers we're using in the Random.Range() and make them into more public parameters for use in the editor:

```
```csharp
public float NextTime = 0f;
public float Timer = 0.5f;
public int Counter = 10;
public int MinHeight = 1;
public int MaxHeight = 10;
public float HorizontalSpacing = 2f;
public float VerticalSpacing = 1f;
void Update ()
{
    if ((Counter > 0 && Time.fixedTime > NextTime)
    {
        NextTime = Time.fixedTime + Timer;
        int randomNumber = Random.Range(MinHeight, MaxHeight);
        for (int i = 0; i < randomNumber; i++)
        {
            GameObject box =
            GameObject.CreatePrimitive(PrimitiveType.Cube);
            box.transform.position = new Vector3(Counter *
            HorizontalSpacing, i * VerticalSpacing, 0);
            Counter--;
        }
    }
}
```
```