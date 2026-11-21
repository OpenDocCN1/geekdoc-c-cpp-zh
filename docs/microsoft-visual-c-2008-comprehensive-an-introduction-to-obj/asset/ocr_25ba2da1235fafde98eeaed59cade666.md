that underlies a visually designed form. The generated code is simply a collection of C# statements and method calls similar to those you have used throughout this book. When you use the Designer in the IDE to design your forms, you save a lot of typing, which reduces the errors you create. As shown in Figure 10-21, it takes quite a bit of code to create even a simple form with a single button. Examine the code piece by piece.

> Because the IDE generates code automatically, it is often more difficult to find and correct errors in programs created using the IDE than in programs you code by hand.

The code in Figure 10-21 contains a list of using statements as follows:

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
```

You have placed many statements like these within your earlier programs. These statements simply list the namespaces for the classes the program will use.

The next code segment in Figure 10-21 creates a namespace using the name the programmer supplied when this C# Windows project was started: namespace WindowsFormsApplication1 . You have been using the System namespace since Chapter 1. Using the IDE, C# creates a namespace for you. The namespace declaration is followed by an opening curly brace and, several statements later, a closing curly brace.

In Figure 10-21, you can see the declaration of the Form1 class as follows:

```
public partial class Form1 : Form
{
    public Form1()
        InitializeComponent();
    }
}
```

The name Form1 was supplied by default; you can change this name using the form's Name property if you want. The Form1 class header shows that the class descends from the Form class. The class header is followed by an opening curly brace, and several lines later, the matching closing brace.

> However, many examples in this book show components with their original names so changes are kept to a minimum and you can concentrate on the topic at hand.

The Form1 class is declared as a partial class. As you might imagine, a partial class contains only part of the class; the rest is spread among multiple files. (The rest of the class will be discussed shortly.)

> In Chapter 7, you learned that partial is a contextual keyword, like get and set.

The Form1 class contains one method—a constructor. It looks like many other constructors you have created: it is public, has no return type, and has the same name as the class. The