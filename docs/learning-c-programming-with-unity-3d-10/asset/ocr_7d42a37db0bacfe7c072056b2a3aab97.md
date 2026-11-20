Enums are declared at the class scope level of visibility. MonsterState is now another new data type. When setting up enum names, it's really important to come up with a convention that's easy to remember.

If you make both the enum MonsterState and mState public, you'll be able to pick the state using a menu in the Unity's Inspector panel. You should consider using enums for setting various things such as weapon pickup types or selecting types of traps.

![](bbox=[0.193, 0.182, 0.815, 0.405])

Then, just as we define any other variable, we declare a variable type and give type a name. This is done with the line MonsterState mState; which gives us mState to use throughout the rest of the Monster class. mState is a variable of type MonsterState. In some instances, we may need to ignore what was set in the editor. To set an enum in code rather than a pop-up, we can use the following code. To use the mState, we need to set it when the Monster.cs is started.

```
void Start ()
{
    mState = MonsterState.standing;
}
```

mState is set to MonsterState.standing; this allows us to use mState in the Update () function to determine what actions we should take. Like before, we could use a series of if statements to pick the actions we could take. For instance, we could execute the following code:

```
//Update is called once per frame
void Update ()
{
    if (mState == MonsterState.standing)
    {
        print("standing monster is standing.");
    }
    if (mState == MonsterState.wandering)
    {
        print("wandering monster is wandering.");
    }
    if (mState == MonsterState.chasing)
    {
        print("chasing monster is chasing.");
    }
    if (mState == MonsterState.attacking)
    {
        print("attacking monster is attacking.");
    }
}
```