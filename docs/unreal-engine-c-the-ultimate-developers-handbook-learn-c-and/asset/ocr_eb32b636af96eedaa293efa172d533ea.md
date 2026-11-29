+   3. Add the following to SetupPlayerInputComponent :
+   PlayerInputComponent->BindAction("LMBDown", IE_Pressed,
+   this, &AMainCharacter::LMBDown);

Now we need to be able to play the Animation Montage. We will create a variable on the MainCharacter class of type UAnimMontage . This is the base class for the Animation Montage, and we will be able to select our CountessAttack montage for this in the Blueprint.

+   4. Add the following to MainCharacter.h , just under the declaration for bAttacking :
+   UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Anims")
+   class UAnimMontage* CountessAttackMontage;

+   5. Now in MainCharacter.cpp , we will play the animation in LMBDown , just under bAttacking = true; , as follows:
+   UAnimInstance* AnimInstance = GetMesh()-
+   >GetAnimInstance();
+   if (AnimInstance && CountessAttackMontage)
+   {
+   AnimInstance->Montage_Play(CountessAttackMontage);
+   }

+   6. And we must add the include for the UAnimInstance class:
+   #include "Animation/AnimInstance.h"

Notice we called GetAnimInstance from the Mesh . Remember, Mesh is inherited by the Character class and is the Skeletal Mesh asset that we chose for our Countess. This variable has the function GetAnimInstance which returns the Anim Instance in the form of a UAnimInstance object. The Anim Instance has a function called Montage_Play , and it takes the Montage as the argument. There are additional arguments which have default values and are thus optional, such as a Play Rate . Notice that before we call this function, we first check to make sure the AnimInstance local variable