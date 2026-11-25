
![](img/500fa2fbde6ba78103d41f877ba6eb8c_193_0.png)

Component diagrams and deployment diagrams are well beyond the scope of this book and chapter.

## 15.1.5 Dia and UML

Dia is a GTK+ based diagram creation program used in Linux or Windows. It's similar to Visio but very lightweight. The benefits are the ability to extend the program's widgets and design capabilities with XML. You can download dia at http://dia-installer.de/. For Mac users it's possible you will also need to install XQuartz. For our purposes 'DIA' contains a special object to draw UML diagrams. Dia also contains a plug-in for python scripting and includes several python scripts to extend, convert, manipulate 'dia' or code resulting from or related to 'dia'. Below is the tool bar and canvas screen:

Figure 0.5:

DIA

![](img/500fa2fbde6ba78103d41f877ba6eb8c_195_0.png)

Let's play with DIA. Select the class widget from the UML widget screen. Click anywhere on the screen. The result should look as follows:

Figure 0.6: DIA class widget

![](img/500fa2fbde6ba78103d41f877ba6eb8c_196_0.png)

The next step is to right click on the widget (or double click for Mac users) and select properties. To delete an object, you can click the object and type (CTRL-X). You should have five tabs at the top of the screen labeled Class, Attributes, Operations, Templates, and Style. Click the 'Class' tab and rename the file Shop. Next, select Attributes. Create 4 attributes by selecting "New" and entering the attributes name in the "Name:" field with the following list items: fruits, meats, dairy, and juice. Your screen should look as follows:

Figure 0.7: DIA UML Properties

![](img/500fa2fbde6ba78103d41f877ba6eb8c_198_0.png)

Now select the Operations tab. Create two operations. The first will be an "__init__". Make sure visibility is Private and the Parameters are fruits, meats, dairy, and juice. Create another operation called 'myprint' with Visibility set to Public. Your screen should look as follows:

Figure 0.8: DIA UML Operations

![](img/500fa2fbde6ba78103d41f877ba6eb8c_199_0.png)

Now save the file as classshop.dia. The next step is to convert the code as follows:

```
dia2code -t python classshop.dia.
```

It will create a file called Shop.py in the same directory where Dia was executed. The file is named after the Class field name on the first tab.

```
class Shop:
    """Class Shop
    """
    # Attributes:
    fruits = None # ()
    meats = None # ()
    dairy = None # ()
    juice = None # ()
    # Operations
    def myprint(self):
        """function myprint
        returns
        """
    return None # should raise NotImplementedError()
    def __init__(self, fruits, meats, dairy, juice):
        """function __init__
        fruits:
        meats:
        dairy:
        juice:
        returns
        """
    return None # should raise NotImplementedError()
```

As you can see, it leaves you with the class structure. All it needs now is to be re-factored. Remove the comments except for attributes as they are a sample placeholders for your future code. Don't forget to remove the extra underscore characters in __init__ to be __init__. I usually swap the constructor with 'myprint' statement. Here is the re-factored code:

```python
fruits = None # ()
meats = None # ()
dairy = None # ()
juice = None # ()
def __init__(self, fruits, meats, dairy, juice):
    self.fruits=fruits
    self.meats=meats
    self.dairy=dairy
    self.juice=juice
def myprint(self):
    print "fruit= ", self.fruits
myclass=Shop("apple","steak","eggs","berry")
myclass.myprint()
```

The program dia2code is by no means perfect. There are tons of other UML editors out there but this one is open source and works with python. The idea is to rapidly prototype something using a visual tool then export it to functional code. There are other UML tools that are more robust but they have weaknesses as well. Cost being the primary weakness. The other is language compatibility. With dia you have a great deal of flexibility. You can sit in a meeting and immediately start flow charting and modeling an application as it is being discussed.

The visual aspects of the code become immensely important for marketing purposes and for managers that have no programming experience. Since documentation is sparse on the web, you can reverse engineer more of “dia uml” details and configuration using “dia2uml” or “autodia”. 'Autodia' will create an xml file as follows:

```bash
autodia -l python -i Shop.py -o newname.xml
```

You can then open the file: dia newname.xml
You may receive errors such as "Taking string value of non-string node". These errors occur when you start initializing the Class and or variables. This is enough information to rapidly prototype an application, and have a visual representation of the code for marketing purposes.

### 15.1.6 Exercises

- 1. Optimize the existing code.

## 16 Game Programming

### 16.1 Game Programming

Have you ever wondered how hard it would be to create a computer game?
Now that you have some practice writing python, you might wonder if
python is good enough for building games. The answer would be an excited
“Oh Yes”. Though you will need to do patiently plan, design and then write
the actual code your game, testing as you code. The bottom line is that it can
be done. You probably want to start with a formal GDD (game design
document), which is a full description of the game in detail and often exceeds
30 pages. It’s very similar to a book proposal but with more technical detail.
Everyone should write a game engine at least once to fully appreciate the
insanity that’s involved with commercial engines such as Unreal, Unity,
Blender and more. When it comes to programming nearly anything, it is ideal
to write code that’s reusable. Methods that draw images or play sounds can be
reused on every game project you decide to create. Before designing a game
engine you must take into consideration essential requirements and basic
limitations. Everything should be mapped out in a tool such as UML on what
the engine specifically targets. For instance a 2D engine will lack 3D drawing
capabilities while 3D can draw amazing graphics but have slower 2D
drawing procedures. The engine should be simple but effective and have a
modular design. The modules should be broken down into 4 main sections:
graphics, audio, input and message passing.
It would also be good to remember that the original game idea you have in
mind will evolve. No matter how clever you are or how graphically skilled
you are, expect that more than 80% of your ideas will change and sometimes
dramatically. This classic 80/20 rule of thumb is informed from talking to
many very experienced game developers.

### 16.1.1 Where to begin?

There is plenty of code out there that is written for beginners. If you have to
start from scratch, there will be many problems. The experts reuse the same
methods over and over; methods such as import, initialize, screen, construct
images, load, main loop, and more. Often the trade secrets are in graphics
acceleration and algorithms.

### 16.1.2 Above all!

It is smart to avoid designing in another person's game engine. The engine
was built specifically for their game development environment and their idea
or perspective. While using their game engine, you will be restricted to their
ideas. This can feel frustrating if you are new to game development. They
could also decide that they want to sell their engine with all the bells and
whistles as a commercial product. You can do this too! It is important to
become very proficient at re-using code. Should you play with game engines?
Absolutely. In fact it is mandatory to explore and find those limitations. The
act of playing with the game engine will give you plenty of ideas. Blender is
an example of a 3D Graphics Modeling tool that can be modified into a 3D
game engine environment. It can be helpful to prototype a new game idea
using an existing game engine.

### 16.1.3 Graphics

Some of the best and most addictive games have mediocre graphics, but they
have quality game play. Graphics can always improve later as you move
forward with your idea.

### 16.1.4 Minimum requirements for a Game Programmer

- 1. **Introduction to programming** - We have covered some of these topics already. But more importantly you need to understand how to solve problems.
- 2. **Programming Languages** - Learning C and C++ would be a great stepping stone toward mastery of game programming. What you develop in python you can easily convert to C/C++. Start with stripping away the libraries. However if you leverage popular graphics libraries such as SDL and OpenGL the changes are few and subtle. You will spend more time dealing with parsers and analyzers.
- 3. **Data Structures and Algorithms** - This is by far the most important topic for programming anything at any level. Testing and mastering arrays, linked lists, binary trees, general trees, hash tables, and heaps will get you a job anywhere. Most people learn them and forget them,
