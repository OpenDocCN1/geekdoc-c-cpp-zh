```
S('ALERT_MESSAGE').fontFamily = 'Arial';
S('ALERT_MESSAGE').fontSize = '12px';
S('ALERT_MESSAGE').padding = '10px';
S('ALERT_MESSAGE').overflow = 'hidden';
S('ALERT_MESSAGE').backgroundColor = '#f0f0f0';
S('ALERT_DIV').border = 'solid';
S('ALERT_DIV').backgroundColor = '#000000';
S('SHADOW_DIV').backgroundColor = '#444444';
O('ALERT_OK').value = 'OK';
O('ALERT_OK').onclick = AlertHide;

Visible(divs)

function AlertHide()
{
    Invisible(divs)
}
```

# # ReplaceAlert()

If you like the alert() plug-in, you can use this one to replace the default JavaScript alert() with it and use it all the time. Figure 13-4 shows the alert() function being called to display the mouse's current coordinates but in fact, the Alert() plug-in is handling the message display, as it has now replaced the default function.

# ## About the Plug-in

This is probably the shortest plug-in in the book, and it requires no arguments to change the default action of alert() to use the new Alert() plug-in.

Figure 13-4 With this plug-in, all calls to alert() will use the new Alert() plug-in.

![](bbox=[0.3, 0.63, 0.85, 0.88])