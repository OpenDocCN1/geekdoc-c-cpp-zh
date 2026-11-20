![](bbox=[0.1, 0.1, 0.72, 0.42])

# FIGURE 18-8

Hovering the cursor over the buttons on the right of the simulator window will tell you what they do. To terminate the simulator, just right-click the simulator window icon in the Windows taskbar and click Close.

> > NOTE Visual Studio has advanced features that allow you to define resources you can use as templates in your XAML. This would allow you to define the nature of a card once in a resource and use the resource to define each card in the UI. This means that if you later needed to change the cards, you would only have to change the resource but a discussion of resource templates is outside the scope of this book.

# Implementing Game Operations

You need to put the framework in place in the MainPage class to make the game work as you want. You will need a few additional data members as well as a number of additional functions. You can do this manually or use the capabilities in Class View you are familiar with. I’ll assume in the text that you’ll add the code directly to the .h or .cpp file for the MainPage class, but you can use Class View facilities if you prefer.

First you must decide what you want to do and how it’s going to work. The elements in each cardGrid cell must be set up so that they represent a particular card. For this you need access to the grid element in each cell, the grid element that contains, and its child shape and textBlock elements that define the front and back of each card. You’ll be referencing the elements that define a card often so you won’t want to extract them every time. None of them have names, so you must find and store references to them somehow.