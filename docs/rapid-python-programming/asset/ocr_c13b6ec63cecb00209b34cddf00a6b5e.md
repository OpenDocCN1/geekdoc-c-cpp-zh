```
| SetOutputWindowAttributes(self, title=None, pos=None, size=None)
```

# Refactoring code:

```
```python
#thirdwx.py
import wx
class Blah(wx.Frame):
    def __init__(self,x,y,z):
        wx.Frame.__init__(self,x,y,z)
        app=wx.PySimpleApp()
        frame=Blah(x=None, y=-1,z="wow")
        frame.Show()
        app.MainLoop()
```
```

# Add a button:

```
```python
#fourthwx.py
import wx
class Blah(wx.Frame):
    def __init__(self,x,y,z):
        wx.Frame.__init__(self,x,y,z)
        panel=wx.Panel(self)
        button=wx.Button(panel,label="press me")
        app=wx.PySimpleApp()
        frame=Blah(x=None, y=-1,z="wow")
        frame.Show()
        app.MainLoop()
```
```

# Get the button to do something like close the Frame.

```
```python
#fifthwx.py
import wx
class Blah(wx.Frame):
    def __init__(self,x,y,z):
        wx.Frame.__init__(self,x,y,z)
        panel=wx.Panel(self)
        button=wx.Button(panel,label="press me")
        self.Bind(wx.EVT_BUTTON,self.closebutton,button)
        def closebutton(self,event):
            self.Close(True)
        app=wx.PySimpleApp()
        frame=Blah(x=None, y=-1,z="wow")
        frame.Show()
```
```