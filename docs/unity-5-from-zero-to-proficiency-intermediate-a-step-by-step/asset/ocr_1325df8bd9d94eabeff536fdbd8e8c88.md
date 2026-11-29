![](bbox=[0.123, 0.082, 0.526, 0.332])

Figure 5-37: Looking at the scene after the baking process is complete

Once this is done, we just need to modify the script ControlNPCFSM.

+   - Please open the script ControlNPCFSM.
+   - Modify the code in the Update method as follows (new code in bold).

```
if (info.IsName("IDLE"))
{
    GetComponent<NavMeshAgent>().Stop();
    print("We are in the IDLE state");
}
else if (info.IsName("ATTACK_CLOSE_RANGE"))
{
    GetComponent<NavMeshAgent>().Stop();
}
else if (info.IsName("FOLLOW_PLAYER"))
{
    GetComponent<NavMeshAgent>().destination
    = GameObject.Find("playerMiddle").transform.position;
    GetComponent<NavMeshAgent>().Resume();
    //You can delete the code that was in this section previously
}
```

In the previous code: