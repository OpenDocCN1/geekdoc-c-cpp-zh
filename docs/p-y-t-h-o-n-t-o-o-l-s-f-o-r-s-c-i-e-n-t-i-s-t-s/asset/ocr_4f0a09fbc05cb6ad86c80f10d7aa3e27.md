A slider bar by itself isn’t much use, but with the interactive class, you have access to the slider value, in this case through the .value attribute. In a new cell, run this code:

```
print(f"Slider value = {slider.value}")
```

This should produce the following output:

```
Slider value = 0
```

# Handling Events

A user interacting with a widget creates an event. For example, a click event occurs when you press a button widget. When you handle an event, you tell your program what to do with the results. This usually involves writing an “event handler” function.

To capture output and ensure that it’s displayed, you must send it to an Output widget or put the information you want to display into an HTML widget. Let’s look at an output example.

Insert a new cell at the bottom of your widgets notebook and then run the following:

```
import ipywidgets as widgets
from IPython.display import clear_output

button1 = widgets.Button(description='Python')
button2 = widgets.Button(description='Go')
button3 = widgets.Button(description='Rust')

output = widgets.Output()

print("Pick your favorite language:")
display(button1, button2, button3, output)

def event_handler(button):
    with output:
        clear_output()
        print("Your favorite language is {}.".format(button.description))

button1.on_click(event_handler)
button2.on_click(event_handler)
button3.on_click(event_handler)
```

This produces the output in Figure 5-23. Clicking a button prints out the button’s description (name).