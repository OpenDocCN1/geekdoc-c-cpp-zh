# 6.12.1 A Basic Example

Begin by examining the ExecutionOrder project; the ExecutionOrderFirst.cs class will look a bit like the following:

```
public class ExecutionOrderFirst : MonoBehaviour
{
    void Awake()
    {
        Debug.Log("First Awake");
    }

    void OnEnable()
    {
        Debug.Log("First OnEnable");
    }

    void Start()
    {
        Debug.Log("First Start");
    }

    void FixedUpdate()
    {
        Debug.Log("First FixedUpdate");
    }

    void Update()
    {
        Debug.Log("First Update");
    }

    private void LateUpdate()
    {
        Debug.Log("First LateUpdate");
        Destroy(this);
    }

    private void OnDisable()
    {
        Debug.Log("First OnDisable");
    }

    private void OnDestroy()
    {
        Debug.Log("First OnDestroy");
    }
}
```