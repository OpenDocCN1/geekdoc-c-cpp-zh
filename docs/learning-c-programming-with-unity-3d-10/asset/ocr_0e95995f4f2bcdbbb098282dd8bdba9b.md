# 1.6 Compiling: Turning Words into Computer Instruction

Once your source code is finished, it is time to compile. Compiling is the process of taking all of your source files and building bytecode. Unity 3D uses Mono, as it is a compiler to generate the bytecode, but Unity 3D does this automatically. Mono is an open-source compiler that runs on many different processors and operating systems.

The combination of central processing unit (CPU) and operating system is often called a platform. Each platform requires a unique native machine code to execute or run. Building code for each platform is called a target. Unity 3D converts the bytecode to a native machine code and can target Mac, PC, Android, and iOS. Native machine code is the set of instructions that directly talk to the CPU and operating system. Unity 3D is a simple way to generate the complex set of instructions for your computer to run. Code that talks directly to the hardware is referred to as "low-level" programming.

There are layers of software between you and the computer's hardware. When writing C# for games using Unity 3D, your code is compiled by Mono. Unity 3D then takes the bytecode from Mono and compiles for a target platform into a native machine code.

Both Unity 3D and Mono are the layers underneath your code and the computer's hardware putting you on a higher level. This is often referred to as a computer layer abstraction. That is why C# is usually considered a high-level programming language.

Programming at a lower level requires much more knowledge of memory management and a wide variety of other APIs that might include graphic cards, physics, sound, and everything else that runs a game. Writing for a layer involves an in-depth knowledge of both the layers below and above the one you're writing for. The computer hardware, such as CPU, graphics card, memory, and storage, live on the lowest level.

Above them is the basic input/output system (BIOS) and software that stores the hardware when you press the Power button. Above that is your computer's operating system and drivers that talk to the hardware. Finally, Unity 3D lives above the operating system, and then your code lives above Unity 3D. That is why we're going to use Unity 3D to write games, and not starting from scratch in raw C++. Otherwise we'll have to spend a few years learning about physics, rendering, and assembly language, or the instruction set that your CPU uses to think.

# 1.7 What We've Learned

As a result, we've figured out what C# is, and what learning how to program will require of you. If you haven't already downloaded Unity 3D from the website https://github.com/badkangaroo/UnityProjects, then do so, as the upcoming chapters will be hands-on tutorials.

Unity 3D is free; there are no fees or royalties that need to be paid to the Unity 3D developers ever. If you want to port your games to iOS or Android that will require a Unity 3D Pro license, then you'll need to pay up. Until then, the free license is all you'll need for learning and sharing your game with your peers on your computer.

# 1.8 Leveling Up

The computer systems in place today have evolved from machines with moving parts. Telling these machines what to do involved setting knobs and switches. Today, we use text organized into statements and logic.

It is difficult to imagine a time when computers were so slow that simple calculations involved waiting for clattering switches to finish moving around to produce an answer. Today, computers complete many billions of calculations in a single second. All too often we take for granted that computers rely on the same concepts and systems that were built nearly a century ago.

Understanding how computers work puts into context how we write software. It is possible to write software without this understanding, but it is harder to appreciate how it works.