inside these widgets, however, leads to a strong dependency between the user interface and the underlying structure of the data. This dependency makes it difficult to reuse the widgets for other types of data or to reuse them in other applications. It also makes it difficult to maintain multiple consistent views of the same data. So, the price for the ease of use and convenience (especially in Qt Designer) is a decrease in flexibility and reusability.

![](bbox=[0.25, 0.27, 0.75, 0.45])

FIGURE 13.1 Widgets and Views

# 13.1 Model-View-Controller (MVC)

> MVC: A Classic Design Pattern
> 
> The Gang of Four [Gamma95] provides a brief but precise description of MVC:
> MVC consists of three kinds of objects. The model is the application object, the view is its screen presentation, and the controller defines the way the user interface reacts to user input. Before MVC, user interface designs tended to lump these objects together. MVC decouples them to increase flexibility and reuse.

Controller code manages the interactions among events, models, and views. Factory methods, delegates, and creation and destruction code in general fall into the realm of the controller. In the Qt framework, much of the controller mechanism can be found in delegates. Delegates control the rendering and editing of individual items in views. Views supply default delegates that are sufficient for most purposes, although you can, if necessary, refine the ways that the default delegates render items by deriving a custom model from QAbstractItemModel.