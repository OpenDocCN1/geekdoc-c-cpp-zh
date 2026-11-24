
![](img/dcee1ad8be3cf272156328b546ca6285_65_0.png)

FIGURE 2-20: A Markdown cell with some Markdown code and text in it.

## Saving and opening notebooks

To save a Jupyter notebook, click the Save button on the toolbar, or choose File > Save and Checkpoint from the menu.

To close a notebook, choose File > Save and Halt from the menu.

Any time that you want to reopen a notebook in the future, open Anaconda and launch Jupyter Notebook from there. Then, navigate to the file you saved and click its filename. The filename will probably show a .ipynb filename extension, as that's standard for Jupyter notebooks.

It's worth noting that when you open the AIO Python folder in VS Code, you'll see the new Jupyter Notebooks folder in the Explorer pane. Keep in mind that we put that folder there just to keep files from this book organized. There wouldn't really be any reason to open that folder in VS Code. The folder is named Jupyter Notebooks because it's just for files you create and manage in the Jupyter Notebook app.

Okay, so we've dug a little deeper in VS Code and Jupyter Notebook here, mostly so that you can save and open Python files and Jupyter Notebooks whenever you want in future chapters. All of these skills will prove useful when you start getting deeper into writing Python code. See you there!

## Chapter 3

### Python Elements and Syntax

Any programming languages focus on things that the computer does and how it does them rather than on the way humans think and work. This one simple fact makes most programming languages difficult for most people to learn. Python is different in that it is based on the philosophy that a programming language should be geared more toward how humans think, work, and communicate than what happens inside the computer. The Zen of Python is the perfect example of that human orientation, so we start this chapter with that.

### The Zen of Python

The Zen of Python is a list of guiding principles for the design of the Python language. (See Figure 3-1.) These principles are actually hidden in an Easter egg (a slang term for something in a programming language or app that’s not easy to find and that serves as a bit of an inside joke to people who have learned enough Python to be able to find it). To get to the Easter egg, follow these steps:

- 1. Launch VS Code from Anaconda Navigator and open your Python 3 workspace.
- 2. If the Terminal pane isn’t open, choose View > Terminal from the VS Code menu bar.
- 3. Type python and press Enter to get to the Python prompt (>>>).

If you get an error message after you enter the python command, don't panic. You just need to remind VS Code which Python interpreter you're using. Choose View > Command Palette from the menu, type python, and then click Python: Select Interpreter and choose the Python 3 version that came with Anaconda.

- 4. Type import this and press Enter.

The list of 19 aphorisms appears. You may have to scroll up and down or make the Terminal pane taller to see them all. But as you can see, the aphorisms are somewhat tongue-and-cheek in their philosophical rhetoric. But the general idea they express is always to try to make the code more human-readable than machine-readable.

```
The Zen of Python, by Tim Peters

Beautiful is better than ugly.
Explicit is better than implicit.
Simple is better than complex.
Complex is better than complicated.
Flat is better than nested.
Sparse is better than dense.
Readability counts.
Special cases aren't special enough to break the rules.
Although practicality beats purity.
Errors should never pass silently.
Unless explicitly silenced.
In the face of ambiguity, refuse the temptation to guess.
There should be one-- and preferably only one --obvious way to do it.
Although that way may not be obvious at first unless you're Dutch.
Now is better than never.
Although never is often better than *right* now.
If the implementation is hard to explain, it's a bad idea.
If the implementation is easy to explain, it may be a good idea.
Namespaces are one honking great idea -- let's do more of those!
```

FIGURE 3-1: The Zen of Python.

The Zen is sometimes referred to as PEP 20, where PEP is an acronym for Python enhancement proposals. The 20 perhaps refers to the 20 Zen of Python principles, only 19 of which have been written down. We all get to wonder about, or make up our own, final principle. But it's all in fun, so don't worry about the twentieth (nonexistent) Zen ... it won't be on any tests.

There are many other PEPs, all of which you can find on the Python.org website at https://www.python.org/dev/peps/. The one you're likely to hear about the most is PEP 8, which is the Style Guide for Python code. The guiding principle for these guidelines is “readability counts” — and what they mean is readable by humans. Admittedly, when you’re first learning Python code, most other peoples’ code will seem like some gibberish scribbled down by aliens, and you may not have any idea what it means or does. But as you gain experience with the language, the style consistency will become more apparent, and you'll find it easier and easier to read and understand other people's code, which is an excellent way to learn coding yourself.

We'll fill you in on Python coding style as we go along in this book. Trying to read about it before actually working on it is sure to bore you to tears. So for now, any time you hear mention of PEP, or especially PEP 8, remember that it's a reference to the Python Coding Style Guidelines from the Python.org website, and you can find it any time you like just by googling pep 8.

Truthfully, this PEP 8 business can be a kind of double-edged sword for learners. On one hand, you don't want to learn a bunch of bad habits only to discover you have to unlearn them later. On the other hand, the formatting demands of PEP 8 are so strict many learners get frustrated just trying to get the stuff to work without having to worry about blank spaces, upper-/lowercase letters, and other details.

To deal with all of this, we will be following and explaining PEP 8 conventions as we go along. You can take it a step further, if you like, by configuring PyLint to help you along. PyLint is a tool that comes with Anaconda that makes suggestions about your code as you're typing. Follow these steps to turn on Pylint and PEP 8 now if you'd like to take it for a spin:

- 1. On the Mac menu, click Code; in Windows, click File on the menu.
- 2. Choose Preferences > Settings.
- 3. Click Workspace Settings.
- 4. Click the three dots near the top-right of the settings and choose Open Settings.json.
- 5. Click Workspace Settings.
- 6. In the Search Settings box, type pylint.
- 7. Touch the mouse pointer to python.linting.enabled, and if that option isn't enabled, click it and select True to enable linting.
- 8. Scroll down and touch the mouse pointer to python.linting.pep8Enabled, click the little pencil icon that shows, and click True.

You'll see a couple of lines added to your Workspace Settings, each starting with python.linting, as shown in Figure 3-2.

![](img/dcee1ad8be3cf272156328b546ca6285_69_0.png)

FIGURE 3-2: Workspace settings with Pylint and PEP 8 enabled.

When you're done, choose File > Save All. Then you can close the settings pages by clicking the X in their tabs. If at any time in the future you feel that the linting is just too much and is actually making it harder for you to learn, you can turn those features off by following these steps:

- 1. Choose Code > Preferences > Settings (on a Mac) or File > Preferences > Settings (in Windows).
- 2. Click Workspace Settings, and then click the three dots and choose Show Modified Settings.

You will see Workspace settings in the non-code format shown in Figure 3-3.

![](img/dcee1ad8be3cf272156328b546ca6285_69_1.png)

FIGURE 3-3: A different view of Workspace Settings.

- 3. If you want to disable just PEP 8 (which is the one that drives most beginners a little crazy), click the checkmark for Python > Linting: Pep8Enabled.

Try things with PEP 8 disabled. If the linting still feels like it's too much, you can repeat the steps and clear the checkmark next to Python > Linting:Enabled.

### Object-Oriented Programming

At the risk of getting too technical/computer science–y, we should mention that there are different kinds of languages and different approaches to designing languages. Perhaps the most successful and widely used model is what’s called object-oriented programming, or OOP for short. It’s a design philosophy that tries to mimic the real world in the sense that it consists of objects, with properties, and methods (actions) that those objects perform.

Take a car, for example. Any one car is an object. Not all cars are exactly the same. Different cars have different properties, such as make, model, year, color, size, and so forth that make them different from one another. And yet, they all serve the same basic purpose ... to get us from point A to point B without having to walk or use some other mode of transportation.

All cars have certain methods (things they can do) in common. We can drive them, steer them, speed them up, slow them down, control the inside temperature, and more using _controls_ within the car that we can manipulate with our hands.

An object in an object-oriented programming language isn’t a physical thing, like a car, because it exists only inside a computer. However, you can have a class (which can think as an object creator, such as a car factory) that can produce many different kinds of objects (cars) for varying purposes (sporty, off-road, sedan). All these objects can be controlled through the controls that all have in common, much as all cars are controlled by the steering wheel, brakes, accelerator, and gearshift.

Python is very much an object-oriented language. This may not be readily apparent when you first start learning because the core language consists of “controls” (in the form of words) that allow you to control all different kinds of objects. You need to learn the core language first so that when you’re ready to start using other people’s objects, you know how to do so. This is sort of like, once you know how to drive one car, you pretty much know how to drive them all. You don’t have to worry about renting a car only to discover that the accelerator is on the roof, the steering wheel on the floor, and you have to use voice commands rather than a brake to slow it down. The basic skill of “driving” applies to all cars.
