work our way up to the more complicated game mechanics.

# # Creating MoveForward and MoveRight Functions

Now let's implement some movement capabilities. First, we'll need to make sure we have the correct input mappings. Go to Edit -> Project Settings -> Input. Notice that we have Move Forward mapped to the W, S, Up, and Down keys and Move Right mapped to the A, D, Left, and Right keys. We'll need to create some callback functions that will respond to these inputs, so let's maneuver back into Visual Studio and look at MainCharacter.h .

The first thing you will likely notice is that our Character -derived class already has a constructor, as well as the BeginPlay , Tick , and SetupPlayerInputComponent functions. Refer to Chapter 5 – The Actor Class for more information on Tick and BeginPlay , and Chapter 6 – The Pawn Class for more information on SetupPlayerInputComponent .

We'll need MoveForward and MoveRight functions, similar to those created in Chapter 6 – The Pawn Class .

+   1. Add the following code, just under the declaration for BeginPlay :
+   
+   /** Called for forwards/backward input */
+   void MoveForward(float Value);
+   
+   /** Called for side to side input */
+   void MoveRight(float Value);

+   2. These functions will need definitions in the MainCharacter.cpp file, so open it and add these under the function body of BeginPlay :
+   
+   void AMainCharacter::MoveForward(float Value)
+   {
+   FVector Forward = GetActorForwardVector();
+   AddMovementInput(Forward, Value);
+   }