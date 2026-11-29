# Figure 12.42: Calling Set Is Attacking on BaseCharacter

21. Now, back in BaseCharacter.cpp, add:

```
void ABaseCharacter::DeathEnd()
{

}
```

DeathEnd will be different for MainCharacter than for Enemy, so we will leave the function body empty here.

Now, we will be overriding some of these functions in the child classes to give them special functionality.

22. In MainCharacter.h, in the second public section, declare the following:

```
virtual void SwordBoxBeginOverlap(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult & SweepResult) override;
```

Now define this function in MainCharacter.cpp :

```
void
AMainCharacter::SwordBoxBeginOverlap(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult & SweepResult)
{
    if (OtherActor)
    {
        AEnemy* Enemy = Cast<AEnemy>(OtherActor);
        if (Enemy)
        {
            if (Enemy->HitParticles)
            {
                const USkeletalMeshSocket* WeaponSocket = GetMesh()->GetSocketByName("WeaponBladeLSocket");
                if (WeaponSocket)
```