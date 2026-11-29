# 4D Programming with a Timer

We can even create a Timer in code without using the Form Designer. There is just one extra step to take and then the new Timer will work like usual—when setting its properties, we have to create an event handler.

Timer timer:

```
//set up the timer
timer = new Timer();
timer.Interval = 20;
timer.Enabled = true;
timer.Tick += new System.EventHandler(TimerTick);
```

When a new event handler is created, then it becomes “visible” to the event handler system in Visual C#, and can be used as an event trigger even when we write the function ourselves (rather than having Visual C# generate it for us). In this example, I want the drawLine() function to run every 20 milliseconds, which is 50 frames per second (50 Hz).

```
public void TimerTick(object source, EventArgs e)
{
    drawLine();
}
```

One final point: we should free memory after we finish with objects created in our programs. Visual C# (or, more specifically, the runtime) will free objects automatically in most cases, but it’s a good programming habit to free memory that you use. This is best done in the Form1_FormClosed event. At a certain point, it becomes too difficult to manage everything in code; some events like this one are best left up to the event handler in the Form Properties. To bring up the Events, open the Form1.cs in design view, then in the Properties window click the Events button (which looks like a lightning bolt). You will see all of the events, as shown in Figure 2.2. I wouldn’t say that freeing memory is crucial, but it’s a good idea.

```
private void Form1_FormClosed(object sender, FormClosedEventArgs e)
{
    device.Dispose();
    surface.Dispose();
    timer.Dispose();
}
```