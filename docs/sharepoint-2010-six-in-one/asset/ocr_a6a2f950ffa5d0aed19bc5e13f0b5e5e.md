When you launch SharePoint Designer, the program queries the SharePoint Server to determine what actions should be available during your design process. This list of available actions is stored as a series of .actions files in the %SPRoot%\Template\1033\Workflow folder. Each .actions file is an XML file that will define different sets of actions that are available, as well how each action should be configured and what options are exposed for each action. Copy one of these .actions files to your desktop, open it up with Notepad or your favorite XML editor, and take a look. Once you read through one it should be self-explanatory how they work. You will see more on this shortly as you deploy your first custom activity.

You begin by creating a new project in Visual Studio. For this example you are going to use the Workflow Activity Library project type. You can use other projects such as the Empty SharePoint project. Once you create this project and give it a name and save location, you will be presented with a blank canvas. Because you will not be dragging and dropping any items from the toolbox onto the canvas at this point, you can simply switch to code view and start adding in the code you need to use.

While the code you put in there can take virtually any form and function, this example shows some important aspects to call out that may not be part of the code you would actually use.

You need two important things in this code. They are:

+   The DependencyProperty: This is the information you enter into the action line of the SharePoint Designer activity.

+   The execution code: This code actually performs the action you need done.

The dependency property consists of two parts:

+   A static variable: public static DependencyProperty TwitterUsernameProperty = DependencyProperty.Register("TwitterUsername", typeof(string), typeof(TwitterActivity));

+   A property that exposes the real value.

The *NAME* of the DependencyProperty variable is important. It needs to be <property>Property. That is, if you want the property to be TwitterUserName, the static variable needs to be TwitterUsernameProperty. Otherwise, it won't compile.

So in the previous line, the name is TwitterUserName. That means the static variable needs to be TwitterUsernameProperty. If this is not correct the project will not compile. The same goes for the property. It should be named TwitterUsername. As you can see from the code in Listing 17-3 it simply exposes the static variable. From the execution code, you also call this property.

The execution of this activity is done by overriding the Execute method (protected override ActivityExecutionStatus Execute(ActivityExecutionContext executionContext)).

In the execute code, do what you want to do, but always use This.property, so you don't talk to the static variable directly. Using "this." will ensure they're always talking to the property, and not the public static DependencyProperty. The code for this action follows in Listing 17-3.