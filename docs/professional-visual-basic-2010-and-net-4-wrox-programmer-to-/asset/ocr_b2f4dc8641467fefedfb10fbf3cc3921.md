The properties haven't just been updated for WPF bindings. Updates and several enhancements related to the design and styles in the application have been applied. It is now possible to do much more core design of your application from within Visual Studio. Unlike in the past where the use of Expression Blend was an expectation, for business applications that need minimal customization it is likely that a developer can add some simple styling to update the application look and feel.

# Modifying the Look of the User Interface

As noted earlier, one of the primary uses for binding is to bind styles and design changes. To demonstrate both this and a new feature of Visual Studio 2010, it is time to make some additional design changes to the application. Prior to Visual Studio 2010, creating a gradient color for a control was easy to do in Expression Blend but difficult to manage in Visual Studio. Thus, the next change that you can make to have your project match the final version of ProVB_WPF_Step3 is to change that green bar acting as a header.

Figure 17-16 shows the new Properties window containing the Rectangle, which is used as a title bar. Here, the background property is being customized. Unlike with Windows Forms, the color-based properties enable you to specify that you want to use a gradient brush. To do so, select the third button above the color window, which is a black-white gradient. Once that is done, you can start adding gradient points in the same manner that a user of Color can add tabs to a document.

![](bbox=[0.102, 0.385, 0.622, 0.822])

FIGURE 17-16

Replicating what was done in Pro VB_WPF_Step3 requires six tags on your gradient bar, and to add those tags you simply click on the bar. Just like adding tabs in Word, you can easily define additional color transition points. By defining the two inner tags as transparent and adjusting their position near the edges of the ButtonBrowse display, you can create a transparent background for the button while creating a gradient on either side of the title bar.