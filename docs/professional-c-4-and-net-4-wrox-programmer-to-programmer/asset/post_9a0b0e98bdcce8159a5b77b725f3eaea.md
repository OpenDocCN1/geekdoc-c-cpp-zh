
```
NavigateUri="/About*" TargetName="ContentFrame" Content="about"/>
</StackPanel>
</Border>
</Grid>
```

The Welcome grid is shown with loading the Silverlight control because it is referenced directly with the Source property from the Frame element. This page just contains a TextBlock element with information about the application, which is contained within a Border element for defining some visual effects that is contained within a Canvas element for positioning.

```
<navigation:Page x:Class="Wrox.ProCSharp.Silverlight.Views.Welcome"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:navigation="clr-namespace:System.Windows.Controls.Navigation;assembly=System.Windows.Controls.Navigation"
    mc:Ignorable="d"
    Title="Welcome Page">
    <Canvas x:Name="LayoutRoot">
        <Canvas.Resources>
            <!-- -- Storyboard Resources -->
        </Canvas.Resources>
        <Border x:Name="border1" Canvas.Left="0" Canvas.Top="0" Width="240"
            Height="80" CornerRadius="9">
            <Border.Effect>
                <DropShadowEffect ShadowDepth="7" BlurRadius="3" />
            </Border.Effect>
            <Border.Background>
                <Color>DarkGreen</Color>
            </Border.Background>
            <Border.BorderBrush>
                <LinearGradientBrush StartPoint="0.5,0" EndPoint="0.5,1">
                    <GradientStop x:Name="gradient1" Offset="0" Color="DarkGreen" />
                    <GradientStop x:Name="gradient2" Offset="0.4" Color="Green" />
                    <GradientStop x:Name="gradient3" Offset="0.7" Color="MediumSeaGreen" />
                    <GradientStop x:Name="gradient4" Offset="0.9" Color="LightGreen" />
                </LinearGradientBrush>
            </Border.BorderBrush>
            <TextBlock HorizontalAlignment="Center" VerticalAlignment="Center"
                Text="Event Registration" FontFamily="Comic Sans MS"
                FontSize="24" Foreground="Wheat" />
        </Border>
    </Canvas>
</navigation:Page>
```

code snippet WCFRegistration/Views/Welcome.xaml

Within the Resources section of the Canvas element, two Storyboard elements are defined to do an animation. This is very similar to the animations you saw in Chapter 35 for WPF. Minor differences can be detected between these technologies with animations; for example, the animations with Silverlight don't define the AccelerationRatio and decelerationRatio properties you know from WPF. However, you can get the same features using key-frame animations or with ease functions. Ease functions were in Silverlight before they became available in WPF, which was extended in .NET 4 to include this feature.

```
<Canvas.Resources>
    <Storyboard x:Name="startStoryboard">
        <DoubleAnimation From="0" To="400" Duration="0:0:0:4"
            Storyboard.TargetName="border1"
            Storyboard.TargetProperty="(Canvas.Left)" />
        <DoubleAnimationUsingKeyFrames
        <CircleEase EasingMode="EaseIn" />
        </DoubleAnimation.EasingFunction>
        </DoubleAnimation>
        <DoubleAnimation
        From="0" To="300" Duration="00:00:4"
        Storyboard.TargetName="border1"
        Storyboard.TargetProperty="(Canvas.Top)" >
        <DoubleAnimation.EasingFunction>
        <BounceEase Bounces="4" EasingMode="EaseIn" />
        </DoubleAnimation.EasingFunction>
        </DoubleAnimation>
    </Storyboard>
    <Storyboard x:Name="endStoryboard">
    <DoubleAnimation To="50" Duration="00:00:4"
    Storyboard.TargetName="border1"
    Storyboard.TargetProperty="(Canvas.Left)" >
    <DoubleAnimation.EasingFunction>
    <CircleEase EasingMode="EaseOut" />
    </DoubleAnimation.EasingFunction>
    </DoubleAnimation>
    <DoubleAnimation
    To="50" Duration="00:00:4"
    Storyboard.TargetName="border1"
    Storyboard.TargetProperty="(Canvas.Top)" >
    <DoubleAnimation.EasingFunction>
    <ElasticEase Oscillations="3" Springiness="4" />
    </DoubleAnimation.EasingFunction>
    </DoubleAnimation>
    </Storyboard>
    <ColorAnimation
    Duration="00:00:4"
    Storyboard.TargetName="gradient1"
    Storyboard.TargetProperty="Color" To="DarkBlue" />
    <ColorAnimation
    Duration="00:00:4"
    Storyboard.TargetName="gradient2"
    Storyboard.TargetProperty="Color" To="Blue" />
    <ColorAnimation
    Duration="00:00:4"
    Storyboard.TargetName="gradient3"
    Storyboard.TargetProperty="Color" To="MediumBlue" />
    <ColorAnimation
    Duration="00:00:4"
    Storyboard.TargetName="gradient4"
    Storyboard.TargetProperty="Color" To="LightBlue" />
    <DoubleAnimation
    Duration="00:00:4" BeginTime="00:00:2"
    Storyboard.TargetName="border1"
    Storyboard.TargetProperty="Width" To="500" />
    <DoubleAnimation
    Duration="00:00:4" BeginTime="00:00:2"
    Storyboard.TargetName="border1"
    Storyboard.TargetProperty="Height" To="300" />
    </Storyboard>
</Canvas.Resources>
```

> Animations and ease functions are explained in Chapter 35, “Core WPF.”

The first storyboard animation, startStoryboard, is started in the OnNavigateTo event handler by invoking the Begin() method. The Completed event of the first storyboard animation is set to a Lambda expression to start the second storyboard, endStoryboard, when the first is completed. When the second storyboard is completed, NavigationService.Navigate() is used to navigate to the Home page.

```
using System;
using System.Windows.Controls;
using System.Windows.Navigation;

namespace Wrox.ProCSharp.Silverlight.Views
{
    public partial class Welcome : Page
    {
        public Welcome()
        {
            InitializeComponent();
        }

        protected override void OnNavigatedTo(NavigationEventArgs e)
        {
            startStoryboard.Completed += (sender1, e1) =>
            {
                endStoryboard.Completed += (sender2, e2) =>
                {
                    NavigationService.Navigate(
                        new Uri("/Home", UriKind.Relative));
                };
                startStoryboard.Begin();
            };
        }
    }
}
```

code snippet WCFRegistration/Views/Welcome.xaml.cs

When you run the application, you can see an animation and the hyperlink buttons, as shown in Figure 38-3.

![](img/70ec1e507fa16a933b9a183760a019c9_1162_0.png)

FIGURE 38-3

## NETWORKING

With Silverlight, networking is in some ways the same as from the .NET Framework stack, but it is also different in important aspects. You have the socket classes HttpRequest and WebClient that you are familiar with from Chapter 24. WCF (Chapter 43) and WCF Data Services (Chapter 32) are available as well. However, only asynchronous methods are available to send and receive requests to and from the network. The UI thread shouldn't be blocked, as this can have a fatal effect for the user.

Before Silverlight 3.0, the only networking stack that could be used from Silverlight was the one that was offered by the browser. Since Silverlight 3.0, this is different; you can use a different HTTP stack as well.

One important restriction for applications running inside a browser on the client was that the client could only access networking services from the same server that the control came from. This has changed since Adobe's Flash technology, but the target server must support this. The Silverlight networking stack checks to see if a Silverlight Policy File named clientaccesspolicy.xml exists on the server. If such a file does not exist, Silverlight also accepts the file crossdomain.xml, which is the same file used with Adobe Flash. The second file is not checked if the first exists, and Silverlight doesn't use all entries from the crossdomain.xml file and requires the entire domain be marked as public if this file is used.

A sample Silverlight Policy File, clientaccesspolicy.xml, is shown here. For the client domain www.cinnovation.com, access is granted to all subpaths. You can restrict the resources that the grant applies to, and also use an * for the domain URI to allow clients to come from anywhere.

```
<?xml version="1.0" encoding="utf-8"?>
<access-policy>
<cross-domain-access>
<policy>
<allow-from http-request-headers="*">
<domain uri="http://www.cinnovation.com"/>
</allow-from>
<grant-to>
<resource path="/" include-subpaths="true"/>
</grant-to>
</policy>
</cross-domain-access>
</access-policy>
```

Let's look at an example that uses networking stacks from Silverlight. For this, an ADO.NET Entity Data Model is created first, to read and write to and from a database across the network.

### Creating an ADO.NET Entity Data Model

The sample Silverlight control is used to write attendee registration information to a database. First, the user must select from a list of events before he can register for an event. The database EventRegistration defines three tables: Events, Attendees, and RegistrationCodes, which are mapped to the ADO.NET Entity Data Model entity classes Event, Attendee, and RegistrationCode, as shown in Figure 38-4.

![](img/70ec1e507fa16a933b9a183760a019c9_1163_0.png)

FIGURE 38-4

> You can read about how to create and use ADO.NET Entity Data Models in Chapter 31, "ADO.NET Entity Framework."
