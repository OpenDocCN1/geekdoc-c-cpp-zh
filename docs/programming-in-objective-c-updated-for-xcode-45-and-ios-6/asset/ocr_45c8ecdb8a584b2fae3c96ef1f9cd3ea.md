# Your First iPhone Application

Returning to your New Project window, select Window-Based Application in the top rightmost pane and then click on the Choose button. When next prompted to enter the project name (in the Save As box), enter the text iPhone_1 and click Save. This also becomes your application’s name by default. As you know from previous projects you created with Xcode, a new project will now be created for you that contains templates for files you’ll want to use. This is shown in Figure 21.4.

![](bbox=[0.28, 0.285, 0.715, 0.525])

Figure 21.4 New iPhone project iPhone_1 is created.

Depending on your settings and previous uses of Xcode, your window might not appear precisely as depicted in Figure 21.4. You can choose to follow along with whatever your current layout resembles or else try to make it match the figure more closely.

In the top-left corner of your Xcode window, you see a drop-down labeled with your current selection of SDK and Active Configuration. Because we’re not developing your application to run directly on the iPhone, you want the SDK set up to run with the iPhone Simulator and the Configuration to be set to Debug. If the drop-down is not labeled Debug, set the appropriate options as shown in Figure 21.5.

# Entering Your Code

Now we’re ready to modify some of your project files. Notice that a class called project-name AppDelegate.h and project-name AppDelegate.m were created for you, where in this example project-name is iPhone_1. The work of handling the various buttons and labels in the type of Window-based application you’re creating gets delegated to a class called project-name AppDelegate, or in this case, iPhone_1 AppDelegate. In this class we’ll define meth-