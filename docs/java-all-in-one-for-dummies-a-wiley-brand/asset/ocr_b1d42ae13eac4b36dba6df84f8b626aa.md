# Listing 3-2: The MouseClicer Program

```
import javax.swing.*;
import java.awt.event.*;
import java.awt.*;
import java.applet.*;
import java.net.URL;

public class MouseClicer extends JFrame
{
    AudioClip click;

    public static void main(String [] args)
    {
        new MouseClicer();
    }

    public MouseClicer()
    {
        this.setSize(400, 400);
        this.setTitle("Mouse Clicer");
        this.addMouseListener(new Clicker());

        URL url = MouseClicer.class.getResource("hit.wav");
        click = Applet.newAudioClip(url);
        this.setVisible(true);
    }

    private class Clicker extends MouseAdapter
    {
        public void mouseClicked(MouseEvent e)
        {
            click.play();
        }
    }
}
```