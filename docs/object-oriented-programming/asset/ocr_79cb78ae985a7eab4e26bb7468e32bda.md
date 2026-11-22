```
checkboxorange.addItemListener(this);
checkpurple.addItemListener(this);
f.setVisible(true);
}

public void itemStateChanged(ItemEvent ae)
{
caption = chboxgrp.getSelectedCheckbox().getLabel();
if((caption.compareTo("red"))==0)
{
f.setBackground(Color.red);
}
else if ((Caption.compareTo("yellow"))==0)
{
f.setBackground(Color.yellow);
}
else if((caption.compareTo("black"))==0)
{
f.setBackground(color.black);
}
else if ((Caption.compareTo("blue"))==0)
{
f.setBackground(Color.blue);
}
else if ((Caption.compareTo("orange"))==0)
{
f.setBackground(Color.orange);
}
else
{
f.setBackground(Color.white);
}
}
public static void main(String as[])
{
colorchooser fill=new colorchooser();
}
}
```

# Q11. WAP to implement a calculator in Java.

Ans. The program to implement calculator in Java is as follows:

```
import java.awt.*;
import java.awt.event.*;

public class myCalculator implements ActionListener
{
String message=" ";
Frame f;
int num1,num2,result;
TextField myTextField;
Button buttonarray[]=new Button[10];
addButton(subButton,mulButton,divButton,clearButton,modButton,EQButton;
char OP;
mycalculator()
{
```