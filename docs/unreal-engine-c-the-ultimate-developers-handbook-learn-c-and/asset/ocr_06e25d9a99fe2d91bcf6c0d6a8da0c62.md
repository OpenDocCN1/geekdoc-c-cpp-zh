# Chapter 5 – The Actor Class

Now that we have a basic understanding of the C++ programming language, we are ready to open Unreal Engine and start making some classes in the engine. We will create a class based off of the Actor class, then learn how to make a Blueprint based off of our Actor . We'll discuss some of the automatically generated files built into the Unreal Engine code base, as well as Unreal Engine's reflection system—a program that observes the game code at runtime, making things like garbage collection (the automatic deletion of unused objects) and code exposure to Blueprints possible. We'll then use the Tick and BeginPlay functions in the C++ class for our Actor . Then we'll learn how special macros can be used to mark variables and functions to expose them to Blueprints. We'll conclude the chapter by adding a component to our Actor , a Static Mesh (a piece of geometry). This will give our Actor a visual representation that we can see in the world.

In this chapter, we'll cover the following topics:

+   • Creating a C++ Class – The Actor
+   • Generated Files, Garbage Collection, and the Unreal Header Tool
+   • Tick and BeginPlay
+   • UPROPERTY Macros
+   • UFUNCTION Macros
+   • Components – Adding a Static Mesh
+   • Getting and Setting an Actor's Rotation and Location

# Creating a C++ Class – The Actor

We will start by creating a new class based off Actor.