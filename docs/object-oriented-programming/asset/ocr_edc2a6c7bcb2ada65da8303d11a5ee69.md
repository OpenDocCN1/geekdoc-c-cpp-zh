```
```java
LabelTextDemo()
{
    this.setLayout (null);
    lab = new Label ("Name");
    lab.setBounds (60, 60, 50, 50);
    tf = new TextField (30);
    tf.setBounds (130, 75, 120, 20);
    this.add (lab);
    this.add (tf);
    addWindowListener (new windowAdapter()
    {
        public void windowClosing (WindowEvent e)
        {
            System.exit (0);
        }
    });
}
public static void main (String args [])
{
    LabelTextDemo c = new LabelTextDemo ();
    c.setTitle ("Adding Label and Text field ");
    // Setting the frame title
    c.setSize (300,300);// setting the frame size
    c.setVisible (true);
}
```
```

In Listing 8, a class named LabelTextDemo is created, which extends the Frame class to use its functionality. Inside this class, you first create the objects of the Label and TextField classes, similar to the way adopted to create the objects of the Button class in Listing 7, and then create the constructor of the LabelTextDemo class.

You have allocated memory to the objects inside the LabelTextDemo class constructor, and set the dimensions of the frame window. The objects are then added to the frame window by using the add() method. Figure 8 displays the output of Listing 8:

![](bbox=[0.41, 0.65, 0.65, 0.83])

# Figure 8: Displaying a Label and a Text Field