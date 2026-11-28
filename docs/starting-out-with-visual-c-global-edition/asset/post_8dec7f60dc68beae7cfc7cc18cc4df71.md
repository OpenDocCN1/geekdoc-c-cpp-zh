
Typically, fields are declared at the top of a class declaration, before any methods. Figure 3-28 shows where you would write field declarations inside a form class. When you are about to write a field declaration, you can insert some blank lines after the class's opening brace ({) and write the field declaration in that space.

### Figure 3-28 Where to insert field declarations

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_186_0.png)

Let's look at an example of a field declaration. Assume that the following statement appears inside a class declaration but not inside any methods. This statement declares an int field named number, initialized with the value 0:

```
private int number = 0;
```

Field declarations are written like any other variable declaration, except that an access modifier usually appears before the data type. In this example, the keyword private is the access modifier. An access modifier specifies how a class member can be accessed by code outside the class. When you use the private access modifier in a field declaration, the field cannot be accessed by code outside the class. It can be accessed only by the methods that are inside the class.

It is a good programming practice to make fields private because private fields are hidden from code outside the class. That prevents code outside the class from changing the values of a class's fields and helps prevent bugs from creeping into your program. You will learn more about this in Chapter 10. Until then, if you declare fields in a class, you should get in the habit of making them private.

> **NOTE:** There are other access modifiers, as you will learn later in this book. If you don't write an access modifier in a field declaration, C# will automatically make the field private. It is still a good idea to write the private access modifier because it makes it evident to anyone reading the code that the field is indeed private.

In the previous field-declaration example, the number field is initialized with the value 0. If a field is a variable of a numeric data type (such as int, double, or decimal), it will be initialized to 0 by default if you do not explicitly initialize it with a value. It is always a good idea to explicitly initialize a field, however, even if you want it to begin with the value 0. This clearly indicates the field's starting value for anyone reading the code.

> **WARNING!** If you do not initialize a string field, it begins with a special value known as null. An error will occur if you attempt to use a string that is set to null.

In a form, fields are useful for storing pieces of data that must be shared among the form's event handlers. For example, in the Chap03 folder of this book's student sample programs (available for download at www.pearsonglobaleditions.com/Gaddis), you will find a project named Field Demo. Figure 3-29 shows the application's form, along with the names of the Button controls.

### Figure 3-29 The Field Demo form

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_187_0.png)

Program 3-5 shows the Form1 code. Notice that in line 16 a string variable named name is declared as a field and initialized with the value "Charles". Next, look at the button event handlers:

- In the showNameButton_Click event handler, line 25 displays a message box showing the value of the name variable.
- In the chrisButton_Click event handler, line 30 changes the value of the name variable to "Chris".
- In the carmenButton_Click event handler, line 35 changes the value of the name variable to "Carmen".

As you can see, all of the event handlers in the Form1 class have access to the name variable. If you run the application and click the Show Name button, a message box will appear displaying Charles, which is the name field's initial value. If you click the Change Name to Chris button and then click the Show Name button, a message box will appear displaying Chris. If you click the Change Name to Carmen button and then click the Show Name button, a message box will appear displaying Carmen.

### Program 3-5 Form1 code for the Field Demo application

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Field_Demo
{
    public partial class Form1 : Form
    {
        // Declare a private field to hold a name.
        private string name = "Charles";

        public Form1()
        {
            InitializeComponent();
        }

        private void showNameButton_Click(object sender, EventArgs e)
        {
            MessageBox.Show(name);
        }

        private void chrisButton_Click(object sender, EventArgs e)
        {
            name = "Chris";
        }

        private void carmenButton_Click(object sender, EventArgs e)
        {
            name = "Carmen";
        }
    }
}
```

## The Lifetime of a Field in a Form Class

When you declare a field in a form class, the field's lifetime is the time during which the form exists. This means that the field will exist in memory as long as the form exists. This is different than the lifetime of a local variable, which exists only while the method in which it is declared is executing. Local variables come and go in memory, but a form's fields exist as long as the form exists.

You can see this in the Field Demo application. The name field is created in memory when the Form1 form is created, and it continues to exist as long as Form1 exists. When one of the event handlers stores a value in the field, that value remains in the field until it is changed again, perhaps by a different event handler. So, fields give you a way of storing values that must not disappear when a particular method ends.

## Precautions

Although fields make it easy to share data among the methods in a class, you should be careful about using them. The overuse of fields can make debugging a class's code difficult, especially if the class has many methods. If an incorrect value is being stored in a field, you will have to track down every statement in the class that accesses the field to determine where the incorrect value is coming from. In most cases, fields should be used only for data that must be shared among multiple methods and must continue to exist in memory when the methods are not executing.

## Constant Fields

A constant field is a field that cannot be changed by any statement in the class. An error will occur if the compiler finds a statement that tries to change the value of a constant field. A constant field is declared with the const keyword and initialized with a value. Here is an example:

```
private const decimal INTEREST_RATE = 0.075m;
```

This statement declares a constant decimal field named INTEREST_RATE, initialized with the value 0.075. Constant fields are typically used to represent unchanging values that are needed by many of a class's methods. For example, suppose a banking program uses a constant field to represent an interest rate. If the interest rate is used in several methods, it is easier to create a constant field, rather than a local named constant in each method. This also simplifies maintenance of the code. If the interest rate changes, only the declaration of the constant field has to be changed, instead of several local declarations.

> NOTE: Because a constant field's value cannot be changed by other statements in the class, you do not have to worry about many of the potential debugging problems that are associated with the overuse of regular, nonconstant fields.

In Tutorial 3-5, you will create an application that uses a field in a form class to hold data, as well as constant fields to represent nonchanging values.

## Tutorial 3-5: Creating the Change Counter Application

VideoNote Tutorial 3-5: Creating the Change Counter Application

In this tutorial, you will create the Change Counter application. The application displays images of four coins, having the values 5 cents, 10 cents, 25 cents, and 50 cents. Each time the user clicks on a coin image, the value of that coin is added to a total, and the total is displayed. Figure 3-30 shows the application's form, with the names of all the controls.

### Figure 3-30 The Change Counter form

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_189_0.png)

- **Step 1:** Start Visual Studio and begin a new Windows Forms Application project named Sale Price Calculator.
- **Step 2:** Set up the application's form as shown in Figure 3-30. Notice that the form's Text property is set to Change Counter. The names of the controls are shown in the figure. As you place each of the controls on the form, refer to Table 3-15 for the relevant property settings.
