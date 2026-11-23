![](bbox=[0.092, 0.088, 0.36, 0.585])

FIGURE 37-10

In the Storyboard designer, you can access the controller associated with the view by clicking an icon in the lower-left corner of the view; this shows the properties of the associated controller (see Figure 37-13). As you select the ViewController, you can see that the Is Initial View Controller setting is enabled. This setting makes this view the initial UI.

The Storyboard designer creates an XML file, where the Button is defined with the button element, and the click event with a connection and an action. The selector defined with the action defines a partial method in the designer-generated code file of the associated controller:

```
<connections>
    <action selector="onButtonClick:" destination="BYZ-38-tor" id="1110"
          eventType="touchUpInside"/>
</connections>
```

# Controller

The controller class associated with the view of the storyboard derives from the base class
UIViewController. The controller manages the interaction between the model and the views of the app.