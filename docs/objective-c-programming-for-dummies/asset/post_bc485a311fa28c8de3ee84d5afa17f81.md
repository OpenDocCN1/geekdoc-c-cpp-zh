
## Chapter 13

## Getting a Handle on Memory Management

### In This Chapter

- Understanding memory management
- Using Automatic Reference Counting (ARC)
- Converting older projects to use ARC

In Chapter 12, I explain object allocation and initialization. You start with `alloc` and `init`. It is `alloc`, if you remember, that sets aside some memory for the object and returns a `pointer` to that memory. This is important to keep in mind because the memory used by this object cannot be used for any other purpose while that object is still in use by some part of your program. If your computer had an infinite amount of memory available for your program to use, this wouldn’t be a problem. But it doesn’t, and so your program needs to manage the memory it allocates — and your program must free up that memory when it’s no longer needed.

Managing the memory allocated for your objects used to be one of the few real hassles in programming with Objective-C. But now there’s a new feature available that removes all the problems that your code could encounter by managing memory in code. Both iOS and Mac OS X applications can take advantage of `Automatic Reference Counting (ARC)`. But a word to the wise: Even if you want to program using ARC, read through this chapter anyway because it really will help solidify your understanding of pointers and objects and what gets passed when you include objects as arguments in messages.

Memory management is not glorious, but it trumps cool in an application. In fact, memory management is probably the single most vexing thing about iOS and Mac OS X programming. It has made countless programmers crazy, and I can’t stress enough how important it is to build memory management into your code from the start. Take it from me, retrofitting can be a nightmare, and I still have dreams where “Hell” is having to go back through an infinite

![](img/c8314d682c4965b9dbd970a67d5e0ed1_310_0.png)

number of lines of code and retrofit memory management code. And if you want to survive Apple's App Store reviewers, your apps need to manage their memory responsibly.

Xcode comes with a feature that makes converting older code to use ARC much easier than walking through each line of code, and I show you how to do that later in this chapter.

## Raising and Terminating Responsible Objects

What with everything else going on, managing memory can be a real challenge, not only to someone new to programming but also to those of us with many lines of code under our belts. Allocating memory when you need it isn't that hard. It is realizing that you don't need an object anymore and then releasing the memory back to the operating system that can be a challenge. If you don't do that, and your program runs long enough, eventually you run out of memory (sooner on an iOS device than a Mac for a variety of reasons — see the upcoming sidebar, “The iOS challenge”) and your program will come crashing down. Long before that you may even notice system performance approaching “molasses in February — outdoors in Hibbing, Minnesota.” Oh, and by the way, if you do free an object (memory) and that object is still being used, you have “London Bridge Is Falling Down” as well. Now, if you created a giant application and run out of memory while all the objects you created are being used, that's one issue, and one I'm not going to deal with here. But if you run out of memory because you have all these objects floating around that no one is using, that's another thing, and it's known as a memory leak.

Now that you've heard about the bad things that can happen with poor memory management, it's time to talk about the things you can do to make managing your app's memory easy. Living the good life with your objects means enabling ARC for your project. ARC makes memory management so easy that it's almost forgotten you need to do it. There are some rules you will have to follow to make sure that you are correctly taking advantage of ARC. But they're pretty easy, and obeying them makes it easier for you to focus on the features of your applications without spending time making sure that all your objects are being managed properly.

## The iOS challenge

Although iOS devices and the Mac both use what is known as virtual memory, unlike the Mac, virtual memory in an iOS device is limited to the actual amount of physical memory. This is because when it begins to run low on memory, iOS frees memory pages that contain read-only content (such as code), where all it has to do is load “the originals” into memory when they’re needed. It doesn’t, like the Mac OS, temporarily store “changeable” memory (such as object data) to the disk to free up space and then read the data back later when it’s needed. This state of affairs limits the amount of memory available.

## Understanding the object life cycle

In the preceding chapter, you find out how to allocate and initialize objects by using a combination of alloc and init. Many objects that you allocate stay around for the duration of your program, and for those objects, all you have to do is, well, nothing really. When your program terminates, they are deallocated, and the memory is returned to the operating system.

But some objects you use for a while to get your money’s worth, and then you’re done with them. When you are done with them, you should return the memory allocated to them back to the OS so that it can allocate that memory for new objects. This is the scenario that can cause problems.

Start by looking at how memory management works.

In Objective-C 2.0 (as opposed to earlier versions), you can manage memory in two ways:

- **Reference counting:** You are the one responsible for doing your part in keeping the system up-to-date on whether an object is currently being used.
- **Automatic Reference Counting:** The compiler takes all the responsibility and does all the work to free up memory when it’s no longer needed.

I cover reference counting first so that you understand what’s actually happening behind the scenes. However, by using ARC, you’ll find almost no need to use reference counting in your projects, unless you’re using code from a project that didn’t or couldn’t take advantage of ARC when it was first created. I cover how to convert older projects to use ARC in the section “Converting Non-ARC Code to ARC.”

## Understanding Reference Counting

Using ARC for all the projects you start from scratch makes managing your objects’ memory very easy. However, there may come a time when you encounter legacy code — Objective-C modules that were originally crafted before ARC. You’ll even find some of this code at the Apple developer website in the Sample Code. Apple does a great job of trying to keep its examples up-to-date, but you may come across that one example that your application just cannot do without, and it’s the one for which Apple hasn’t provided an ARC version. In this section, I give you instruction about manual memory management so you understand exactly what the retain, release, and autorelease methods are all about. This section is all about reference counting, which is how an Objective-C application keeps track of whether an object is still being used by some code, somewhere in your application.

## Managing memory, retro-style

In many ways, Objective-C is like the coolest guy in your school, who now makes a seven-figure income bungee jumping and skateboarding during the summers while snowboarding around the world in the winter.

In other ways, though, Objective-C is like the nerd in your class who grew up to be an accountant and reads the Financial Times for fun. Memory management falls into this category.

In fact, manual memory management is simply an exercise in counting. To manage its memory, Objective-C (actually Cocoa) uses a technique known as reference counting. Every object has its own reference count, or retain count. When an object is created via alloc or new — or through a copy message, which creates a copy of an object, but has some subtleties beyond the scope of this book — the object’s retain count is set to 1. As long as the retain count is greater than 0, the memory manager assumes that someone cares about that object and leaves it alone. It is your responsibility to maintain reference count by directly or indirectly increasing the retain count when you are using an object, and then decreasing it when you are finished with it. When the retain count goes to 0, Cocoa assumes that no one needs it anymore. Cocoa automatically sends the object a dealloc message, and after that, its memory is returned to the system to be reused. As part of your responsibility for manual memory management, you may need to override dealloc to release any related resources that the object being deallocated might have allocated.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_313_0.png)

Never invoke dealloc directly — Cocoa sends the dealloc message to your object at the right time.
