
### Figure 12.42: Calling Set Is Attacking on BaseCharacter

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
void AMainCharacter::SwordBoxBeginOverlap(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult & SweepResult)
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
                {
                    FVector SocketLocation = WeaponSocket->GetSocketLocation(GetMesh());
                    UGameplayStatics::SpawnEmitterAtLocation(GetWorld(), Enemy->HitParticles, SocketLocation, FRotator(0.f), false);
                }
            }
            if (Enemy->HitSound)
            {
                UGameplayStatics::PlaySound2D(this, Enemy->HitSound);
            }
            if (DamageTypeClass)
            {
                UGameplayStatics::ApplyDamage(Enemy, Damage, GetController(), this, DamageTypeClass);
            }
        }
    }
}
```

And include these files:

```
#include "AIEnemy.h"
#include "Engine/SkeletalMeshSocket.h"
#include "Kismet/GameplayStatics.h" (if not already included)
```

We first ensure OtherActor is valid, then cast it to AEnemy and store it in local variable Enemy.

We check Enemy, then Enemy->HitParticles. If HitParticles is set, this if check will succeed.

We next want to access the socket that we placed about two-thirds of the way up the sword blade, which we called WeaponBladeLSocket. We access this by first calling GetMesh to get the skeletal mesh, then calling GetSocketByName, which takes the name of the socket. We pass in the string literal "WeaponBladeLSocket". This function returns a USkeletalMeshSocket*, so we store it in the local variable WeaponSocket of the same type. We make it const to ensure it isn't changed.

After checking to make sure the socket is valid, we call GetSocketLocation on the socket to get its location. GetSocketLocation requires the mesh to which the socket belongs, so again, we pass in the mesh returned by GetMesh. We store this location in a local FVector called SocketLocation.

Then we call the function SpawnEmitterAtLocation, which belongs to UGameplayStatics. This function spawns a particle emitter.

- The first argument is the World object, supplied via GetWorld.
- The next argument is the particle system. We access the Enemy's HitParticles. This way, we can have many different types of enemies, each with their own unique hit particles.
- The next argument is an FVector for the location at which to spawn the particle emitter.
- The next argument is an FRotator for the rotation, for which a simple zero rotator will suffice.
- The final argument is a Boolean for whether or not to automatically destroy the particle emitter. Our particle emitter will only play once, so we can use false here.

Next, we check Enemy's HitSound. If this is not null, we call PlaySound2D, another function that belongs to UGameplayStatics. The first argument is a world context object, for which we pass in this. Next is the sound, which is of type USoundBase. We pass in Enemy->HitSound. The result will be that the selected sound will be played. We simply must set this property in the Enemy Blueprint.

Finally, we check to make sure DamageTypeClass is set. We need a variable of type DamageTypeClass to pass into the ApplyDamage function, which we then call. ApplyDamage belongs to UGameplayStatics.

- This function first takes a damaged Actor as the first argument. We are damaging the Enemy, so we pass it in here.
- Next is the damage amount, for which we pass in Damage, which we are inheriting from BaseCharacter. Next is the instigator, which is the Controller of the damage causer. We simply pass in the value returned by GetController.
- Next is the actual damage causer, for which we pass in this.
- Finally, we pass in the DamageTypeClass.

23. Now open Unreal Engine and in the Enemy_BP Blueprint, set values for HitParticles, HitSound, and DamageTypeClass, as follows:

![](img/a1b5599f48baeb859393ce93e4e978a5_515_0.png)

Figure 12.43: Setting Values for HitParticles, HitSound, and DamageTypeClass

For HitParticles, select p_Countess_BladeSiphon_HitFX. For HitSound, select Countess_Effort_Ability_Q. These come with the countess package that we downloaded for free from the Epic Marketplace. For DamageTypeClass, select DamageType, which is the basic damage type class. For more information on damage types, visit the Unreal Engine documentation.

24. For simplicity's sake, select the same assets for these items in the MainCharacter_BP Blueprint.

25. Next, in MainCharacter.h, declare:

```
virtual void DeathEnd() override;
```

We will be overriding this to give the MainCharacter unique dying abilities. Since the parent version on BaseCharacter is marked UFUNCTION, we do not need to mark it here as UFUNCTION. It will inherit the UFUNCTION quality, including being BlueprintCallable. Define them in MainCharacter.cpp as follows:

```
void AMainCharacter::DeathEnd()
{
    UKismetSystemLibrary::QuitGame(this, Cast<APlayerController>(GetController()), EQuitPreference::Quit, true);
}
```

We will simply use the function QuitGame, which belongs to UKismetSystemLibrary, to exit the game if the Main Character dies. The first argument is the Controller, for which we pass in GetController. Next is an enum constant of type EQuitPreference. Using EQuitPreference::Quit will simply result in the game session terminating.

26. Now we must override these functions in the Enemy class. Declare the following in Enemy.h in a public section:

```
virtual void SwordBoxBeginOverlap(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult & SweepResult) override;

virtual void Die(AActor* Causer) override;
virtual void DeathEnd() override;
```

27. Define them in Enemy.cpp, starting with:

```
void AEnemy::SwordBoxBeginOverlap(UPrimitiveComponent* OverlappedComponent, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult & SweepResult)
{
    if (OtherActor)
    {
        AMainCharacter* Main = Cast<AMainCharacter>(OtherActor);
        if (Main)
        {
            if (Main->HitParticles)
            {
                const USkeletalMeshSocket* WeaponSocket = GetMesh()->GetSocketByName("WeaponBladeLSocket");
                if (WeaponSocket)
                {
                    FVector SocketLocation = WeaponSocket->GetSocketLocation(GetMesh());
                    UGameplayStatics::SpawnEmitterAtLocation(GetWorld(), Main->HitParticles, SocketLocation, FRotator(0.f), false);
                }
            }
            if (Main->HitSound)
            {
                UGameplayStatics::PlaySound2D(this, Main->HitSound);
            }
            if (DamageTypeClass)
            {
                UGameplayStatics::ApplyDamage(Main, Damage, GetController(), this, DamageTypeClass);
            }
        }
    }
}
```

And include the following:

```
#include "MainCharacter.h"
#include "Engine/SkeletalMeshSocket.h"
#include "Kismet/GameplayStatics.h"
```

Notice that the implementation of this function for Enemy is the same as that for MainCharacter, except that we are casting OtherActor to AMain instead of AEnemy. Rather than using Enemy to access HitParticles and HitSound, we use Main.

28. Next we define our override for DeathEnd:

```
void AEnemy::DeathEnd()
```
