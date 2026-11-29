```
else if (info.IsName("HIT"))
{
    GetComponent<NavMeshAgent>().Stop();
}
else if (info.IsName("SHOOT"))
{
    GetComponent<NavMeshAgent>().Stop();
    transform.LookAt(GameObject.Find("playerMiddle").transform);
    if (info.normalizedTime%1.0 >= .98)
    {
        GameObject.Find("FPSController").GetComponent<ManagePlayerHealth>().decreaseHealth(5);
    }
}
```

In the previous code:

+   • We check that we are in the state HIT; in this case, we make sure that the NPC is not navigating (i.e., that its is stopped).
+   • We then check for the state SHOOT; in this case, we also make sure that the NPC is not navigating (i.e., that its is stopped).
+   • We then make sure that the NPC is looking in the direction of the player before starting to shoot.
+   • We finally decrease the health of the player, following the same principle as the one we have used for the state ATTACK_CLOSE_RANGE.

Please play and test the scene and make sure that the NPC reacts as predicted (e.g., following the player, or shooting after being hit).

As you check the scene, you may notice that when the NPC is shooting, it has no gun yet in its hand; this is because the animation created did not include the weapon, so we need to add a gun object to this NPC when it is shooting.

So let's add this object:

+   • You can download a gun object form the following site and link (this model was created by Dennis Haupt):
+   http://tf3dm.com/3d-model/45-acp-smith-and-wesson-i3999.html
+   • In case this link is not available anymore, it is also included in the resource pack, in the folder 3D models | handgun (with the permission of the author of this object).