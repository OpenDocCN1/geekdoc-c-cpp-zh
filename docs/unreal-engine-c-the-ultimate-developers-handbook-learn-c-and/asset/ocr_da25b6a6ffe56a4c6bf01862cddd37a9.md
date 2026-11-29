ignore, overlap, or block other types of objects already, a special
Trace Channel can be used (if you don't wish to use the others)
called Visibility . We will use this channel with our line trace. In
MainCharacter.cpp , add the following code to Tick :

```
FHitResult HitResult;
FVector Start = GetActorLocation() + FVector(0.f, 0.f, 75.f);
FVector End = Start + GetActorForwardVector() * 500.f;
FCollisionQueryParams CollisionQueryParams;
CollisionQueryParams.AddIgnoredActor(this);
GetWorld()->LineTraceSingleByChannel(HitResult, Start, End,
ECollisionChannel::ECC_Visibility, CollisionQueryParams);
```

```
if (HitResult.bBlockingHit)
{
DrawDebugSphere(GetWorld(), HitResult.Location, 15.f, 12,
FColor::Red, false, 5.f);
}
```

Notice that the function LineTraceSingleByChannel takes several
parameters. The first is of type FHitResult . Recall from Chapter 8 –
Collision that the FHitResult struct can be used for Hit Events, storing
data about the even such as the hit location and the hit Actor. We
create an FHitResult called HitResult . We also create a Start and
End vector to determine the starting and ending locations for the line
trace. The function also takes an object of type
FCollisionQueryParams as an optional parameter that can specify
details about the collision query, such as Actors to ignore. We use its
built-in function AddIgnoredActor , which can take a pointer to the
Actor you wish for the query to ignore. The Unreal Engine
documentation site shows the other functions belonging to this
struct , including AddIgnoredActors , which allows you to supply a
TArray of Actor pointers.

Next, we call GetWorld to get the UWorld object, then use it to call
LineTraceSingleByChannel . We first pass in HitResult , then Start ,
End , the Collision Channel selection (we chose ECC_Visibility ), and
finally, CollisionQueryParams . Since we are calling this function in