# Listing 3-2: The Pizza Order Program

```
import javax.swing.*;
import java.awt.event.*;
import java.swing.border.*;

public class Pizza extends JFrame
{
    public static void main(String [] args)
    {
        new Pizza();
    }

    private JButton buttonOK;
    private JRadioButton small, medium, large;
    private JCheckBox pepperoni, mushrooms, anchovies;

    public Pizza()
    {
        this.setSize(320,200);
        this.setTitle("Order Your Pizza");
        this.setDefaultCloseOperation(
        JFrame.EXIT_ON_CLOSE);

    JPanel mainPanel = new JPanel();
    JPanel topPanel = new JPanel();
    Border b1 =
    BorderFactory.createTitledBorder("Size");
    sizePanel.setBorder(b1);

    ButtonGroup sizeGroup = new ButtonGroup ();

    small = new JRadioButton("Small");
    small.setSelected(true);
    sizePanel.add(small);
    sizeGroup.add(small);

    medium = new JRadioButton("Medium");
    sizePanel.add(medium);
    sizeGroup.add(medium);

    large = new JRadioButton("Large");
    sizePanel.add(large);
    sizeGroup.add(large);

    mainPanel.add(sizePanel);

    JPanel topPanel = new JPanel();
    Border b2 =
    BorderFactory.createTitledBorder(
    "Toppings");
    topPanel.setBorder(b2);
```