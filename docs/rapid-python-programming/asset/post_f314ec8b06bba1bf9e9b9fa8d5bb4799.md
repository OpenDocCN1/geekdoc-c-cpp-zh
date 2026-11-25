
## 10.1.1 PythonCard

It can be very tedious to develop a GUI application without an Integrated Development Environment (IDE). Below are three IDEs that support python:

- 1. Open Komodo
- 2. PyQT
- 3. Eclipse

Eclipse is a very popular IDE primarily used for Java or C programming. It supports WxWidgets and python. Should your application reach a high level of complexity, you might find yourself using Eclipse. Because Eclipse is beyond the scope of this book, I would like to instead introduce PythonCard. PythonCard is a GUI construction kit that uses the Python language. "The PythonCard motto is: 'Simple things should be simple and complex things should be possible.'"

The goal with this book as with PythonCard's motto is to develop graphical applications quickly. PythonCard separates the presentation from the application logic by using a resource file to define the presentation using dictionaries. The application logic is a separate python file. This allows the developer to concentrate on application logic rather than tedious aspects of the widgets size, position, color, and feature. To get started with our first application, download “PythonCard” from http://pythoncard.sourceforge.net

```python
#pcard1.py
from PythonCard import model
class blah(model.Background):
    pass
if __name__=="__main__":
    app=model.Application(blah)
    app.MainLoop()
```

Now if you try to run the script, you will get an error because you need to create a resource file using "resourceEditor".

Figure 0.1:
pycard template

![](img/500fa2fbde6ba78103d41f877ba6eb8c_125_0.png)

### Standard Template with File->Exit menu

- File
- Edit
- Component
- Options
- View
- Help

### resourceEditor Property Editor (as supersue

Name : Class

Properties

name:

Like the samples you can select a Component and choose TextField. Save the file as 'pcard1.rsrc.py'. When you run 'pcard1.py', a window should display with your newly added TextField entry.

The application class is where we define a method for each event you wish to handle. The method name is important as it determines which block of code is executed. The form of method name is on_(component_name)_(event name).

Here is a list of components

- BitmapCanvas
- Button
- Calendar
- CheckBox
- Choice
- CodeEditor
- ComboBox
- Gauge
- Grid
- HtmlWindow
- IEHtmlWindow
- Image
- ImageButton
- List
- MultiColumnList
- Notebook
- PasswordField
- RadioGroup
- Slider
- Spinner
- StaticBox
- StaticLine
- StaticText
- TextArea
- TextField
- ToggleButton
- Tree

The events are automatically bound to each component and are as follows:

- gainFocus
- loseFocus
- mouseContextDoubleClick
- mouseContextDown
- mouseContextUp
- mouseDoubleClick
- mouseDown
- mouseDrag
- mouseEnter
- mouseLeave
- mouseMiddleDoubleClick
- mouseMiddleDown
- mouseMiddleUp
- mouseMove
- mouseUp
- timer
- mouseClick
- closefield
- keyPress

Attributes such as 'backgroundcolor', command string, font, 'foregroundColor', name position, size, 'toolTip', and visible exist for each component. PythonCard has over “65+” application examples with the installation package including a samples file that lists all of them at once.

## 10.1.2 PythonCard Application

PythonCard is a graphical WYSIWYG tool to develop a WxWidget interface for your project. It is the resourceEditor that creates an XML file with the correct coordinates for each widget such as text field, button etc... You leverage the PythonCard API by passing your data into each method as a dictionary file. Let's create our first pythoncard application. We will start with a simple script.

```python
# basic file write
#bfile.py
def FileWrite(d):
    f=open('file.txt','a')
    f.write(d)
    f.close()
if __name__=='__main__':
    d=raw_input("enter something: ")
    FileWrite(d)
```

In the example above, we are using raw_input to write something to a file. It is important to verify everything step-by-step. Below is a test script to verify that the file will write properly.

```python
#test.py
from bfile import *
d=raw_input('enter something: ')
FileWrite(d)
```

When we run this script, we should see that the data entered appears in the 'file.txt'. Next, we import this into our new application.

```python
#app.py
from PythonCard import model
from bfile import *
class Minimal(model.Background):
    # pass
    def on_submit_mouseClick(self, event):
        namef = str(self.components.fname.text)
        name1 = str(self.components.lname.text)
        self.components.stest.text=''
        FileWrite(namef)
        FileWrite(name1)
        self.components.fname.text='' # clear text field
        self.components.lname.text='' # clear
        self.components.stest.visible=1
        self.components.stest.text=namef
    if __name__ == '__main__':
        app = model.Application(Minimal)
        app.MainLoop()
```

Run the **resourceEditor** program and create an event method. The key is to assign a component to 'namef' and 'name1'. The file write is not evident in the application like it is when done behind the scenes. We have two other components for the text field. The last two components become visible after the 'bsubmit' button is clicked. When you build the method, the widget name gets changed to 'on_bsubmit_mouseClick'. Note that the application writes to the 'file.txt' behind the scenes.

Figure 0.2:
pcard apartment complex list

### Apartment Complex List

- File

### Apartment Complex Check in

- Firstname:
- Lastname:
- Room:
- Submit

In the image to the right of the Firstname: field there is a StaticText called 'test' that is not visible by default. We are doing everything with all the components.

We are assigning (self.components.fname.text) to 'namef'...

- Here is the resource file:

```python
{'application': {'type':'Application',
'name':'Minimal',
'backgrounds': [
{'type': 'Background',
'name':'bgMin',
'title':'Apartment Complex List',
'size': (729, 639),
'menubar': {'type':'MenuBar',
'menus': [
{'type': 'Menu',
'name':'menuFile',
'label':'File',
'items': [
    {'type':'MenuItem',
    'name':'menuFileExit',
    'label':'E&xit\tAlt+X',
    'command':'exit',
    },
    ],
},
],
},
'components': [
    {'type':'StaticText',
    'name':'stest',
    'position':(318, 85),
    'text':'StaticText',
    'visible':False,
    },
    {'type':'Button',
    'name':'bsubmit',
    'position':(120, 231),
    'label':'Submit',
    },
    {'type':'StaticText',
    'name':'sroom',
    'position':(45, 189),
    'font':{'style': 'bold', 'faceName': u'Sans', 'family': 'sansSerif', 'size': 12},
    'text':'Room:',
    },
    {'type':'TextField',
    'name':'room',
    'position':(120, 181),
    },
    {'type':'StaticText',
    'name':'title',
    'position':(210, 13),
    'font':{'style': 'bold', 'faceName': u'Sans', 'family': 'sansSerif', 'size': 14},
    'text':'Apartment Complex Check in',
    },
    {'type':'TextField',
    'name':'lname',
    'position':(120, 128),
    'size':(170, 31),
    },
    {'type':'StaticText',
    'name':'slname',
    'position':(9, 140),
    'font':{'style':'bold', 'faceName': u'Sans', 'family':'sansSerif', 'size': 12},
    'text':'Lastname:',
    },
    {'type':'StaticText',
    'name':'sfame',
    'position':(7, 85),
    'font':{'style':'bold', 'faceName': u'Sans', 'family':'sansSerif', 'size': 12},
    'text':'Firstname:',
    },
    {'type':'TextField',
    'name':'fname',
    'position':(121, 78),
    'size':(170, 31),
    },
] # end components
} # end background
] # end backgrounds
}
```

### 10.1.3 Summary:

Even with an IDE, you can spend a lot of time in Wx-widgets, making your application more presentable and complex. With PythonCard you have plenty of examples to use and reuse. PythonCard meets our criteria for rapid application development and portability.

## 11 Sockets and Databases

### 11.1 socket programming

Python has several modules which give access to the application layer such as FTP, HTTP, Telnet, SSH, etc. There are times when you need to implement your own application layer protocol. To do this we use ( sockets).

```python
>>>help('socket')
```
