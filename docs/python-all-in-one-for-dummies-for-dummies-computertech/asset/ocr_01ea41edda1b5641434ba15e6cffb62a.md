# Using Python Modules

One of the secrets to Python's success is that it's comprised of a relatively simple, clean, core language. That's the part you really need to learn first. In addition to that core language, there are many, many modules out there that you can grab for free and access from your own code. These modules are also written in the core language, but you don't really need to see that or even know it, because you can access all the power of the modules from the basic core language.

Most modules are for some kind of specific application like science or numbers or artificial intelligence or working with dates and time or ... whatever. The beauty of it is that somebody else (probably a lot of people) spent a lot of time creating, testing, and fine-tuning a module so you don't have to. You just have to import whichever modules you want into your own .py file, and use the modules' capabilities as instructed in the documentation that's available for each module.

The preceding sample Magic 8 Ball program starts with this line:

```
import random
```

As it turns out, the core Python language has nothing built into it to generate a random number. Although we could probably figure out some way to make one, there's no need to because somebody else has already figured out how to do this and made the code freely available. Starting our program with import random tells the program we want to use the capabilities of that module to generate a random number. Then, later in the program, we generate a random number between 1 and 8 with this specific line of code:

```
answer = random.randint(1,8)
```

Using the existing module saves me from having to reinvent the wheel trying to figure out how to make a random number from the core language. And there are literally hundreds of free modules for Python, which means you pretty much never have to reinvent any wheels. You just need to know which module to import into your program.

Now, you may be wondering where all the modules are located and where you can get them. Well, truthfully, they're all over the place online. But chances are, you will never need to go and download one because you already have all the most widely used modules in the world. You have them because they came along with Anaconda when you downloaded and installed that. To see for yourself, follow these steps:

+   1. Open Anaconda in the usual manner on your computer.
+   2. Click Environments in the left column.