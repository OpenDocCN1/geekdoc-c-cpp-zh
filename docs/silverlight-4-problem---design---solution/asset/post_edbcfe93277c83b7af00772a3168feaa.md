
## Shared Hosting Providers

When you have completed all of the necessary work required to implement the supplemental pages, you will finally be in a position to deploy the site to the Web and start registering new users. When looking for potential hosting providers for FitnessTrackerPlus, you will no doubt find many viable options. However, you should remember that whatever your choice, it must satisfy your site requirements. In this case, you need a hosting provider that supports ASP.NET, Silverlight 4, WCF RIA Services, and of course SQL Server 2008. I don’t think I need to mention that the hosting provider also needs to be running a recent version of IIS as well.

Although there are many possible choices for hosting providers, the one that stands out, at least in my personal experience, is Discount ASP.NET. I have been using Discount ASP.NET for several years to host my own ASP.NET and Silverlight solutions and have had nothing but a positive experience. For FitnessTrackerPlus, the decision to use Discount ASP.NET was an easy one, not only because of my personal experience with it, but also because Discount ASP.NET has a habit of always supporting the latest and greatest .NET technology on their servers. You won’t always find hosting providers that are willing to install beta technology on their shared servers, but more often than not you will be able to run just about any new Microsoft-based technology on Discount ASP.NET provided there is at least a Go-Live license available. Personal experience aside, Discount ASP.NET is one of the few hosting providers that currently supports all the FitnessTrackerPlus requirements such as Silverlight 4, SQL 2008, and WCF RIA Services. I understand that in many cases these requirements do not involve a specific installation to be performed on a server but some hosting providers will actually prevent you from using these technologies until the absolute final releases are available.

As you will see, Discount ASP.NET provides many tools that come in handy not only during the deployment of the FitnessTrackerPlus application but also when you’re performing any ongoing site maintenance. It is also one of the few hosting providers that offer a full developer API. The API provides programmatic access to many of the tools, settings, and utilities available from the main Control Panel page.

## SOLUTION

This section covers the implementation of the contact page. After this is complete, you will see how to implement a simple password reset system that helps users who may have forgotten the password that they created during the initial registration process. Finally, you will see step by step how to build a release version of the application and deploy it to a Microsoft-certified shared hosting provider, making it available to everyone on the Web.

## Creating the Contact Page

The first step in creating the contact page is to implement a user interface that contains a ComboBox with a list of reasons for contact, a TextBox to hold the name of the person leaving the message, another TextBox to hold the message, and finally a CAPTCHA image and TextBox control that will cut the amount of generated automated spam entries. In Listing 12-1, an Image control named Captcha acts as a placeholder for the dynamically generated CAPTCHA image.

## LISTING 12-1: Contact.xaml

```
<navigation:Page x:Class="FitnessTrackerPlus.Views.Contact"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:lns="clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Navigation"
    Title="FitnessTrackerPlus - Contact">
    <navigation:Page.Resources>
        <Style x:Key="BorderStyle" TargetType="Border">
            <Setter Property="BorderBrush" Value="#FF000000" />
            <Setter Property="BorderThickness" Value="3" />
            <Setter Property="Width" Value="600" />
        </Style>
        <Style x:Key="MainStackPanelStyle" TargetType="StackPanel">
            <Setter Property="HorizontalAlignment" Value="Center" />
        </Style>
        <Style x:Key="ReasonStackPanelStyle" TargetType="StackPanel">
            <Setter Property="Orientation" Value="Horizontal" />
        </Style>
        <Style x:Key="ReasonStyle" TargetType="ComboBox">
            <Setter Property="Margin" Value="10,0,0,0" />
        </Style>
        <Style x:Key="MessageStackPanelStyle" TargetType="StackPanel">
            <Setter Property="Orientation" Value="Horizontal" />
            <Setter Property="Margin" Value="0,20,0,0" />
        </Style>
        <Style x:Key="NameTextBoxStyle" TargetType="TextBox">
            <Setter Property="Width" Value="200" />
            <Setter Property="Height" Value="25" />
            <Setter Property="Margin" Value="10,0,0,0" />
        </Style>
        <Style x:Key="MessageTextBoxStyle" TargetType="TextBox">
            <Setter Property="AcceptsReturn" Value="True" />
            <Setter Property="Width" Value="400" />
            <Setter Property="Height" Value="200" />
            <Setter Property="Margin" Value="10,0,0,0" />
        </Style>
        <Style x:Key="SubmissionTextStyle" TargetType="TextBlock">
            <Setter Property="Margin" Value="0,20,0,0" />
        </Style>
        <Style x:Key="SubmissionStackPanelStyle" TargetType="StackPanel">
            <Setter Property="Orientation" Value="Horizontal" />
            <Setter Property="HorizontalAlignment" Value="Center" />
            <Setter Property="Margin" Value="0,10,0,0" />
        </Style>
        <Style x:Key="CaptchaTextBoxStyle" TargetType="TextBox">
            <Setter Property="Margin" Value="10,0,0,0" />
            <Setter Property="Width" Value="100" />
            <Setter Property="Height" Value="25" />
            <Setter Property="HorizontalContentAlignment" Value="Center" />
        </Style>
        <Style x:Key="SubmitButtonStyle" TargetType="Button">
            <Setter Property="HorizontalAlignment" Value="Center" />
            <Setter Property="Margin" Value="0,10,0,20" />
            <Setter Property="Content" Value="Submit Message" />
        </Style>
    </navigation:Page.Resources>
    <Border Style="{StaticResource BorderStyle}">
    <StackPanel Style="{StaticResource MainStackPanelStyle}">
    <StackPanel Style="{StaticResource ReasonStackPanelStyle}">
    <TextBlock Text="Please select the reason for contacting us" />
    <ComboBox x:Name="ReasonComboBox" Style="{StaticResource ReasonStyle}">
    <ComboBox.Items>
    <ComboBoxItem Content="General Feedback" />
    <ComboBoxItem Content="Technical Problems" Tag="1" />
    <ComboBoxItem Content="Abuse/Complaints" Tag="2" />
    <ComboBoxItem Content="Sales and Marketing" Tag="3" />
    </ComboBox.Items>
    </ComboBox>
    </StackPanel>
    <StackPanel Style="{StaticResource MessageStackPanelStyle}">
    <TextBlock Text="Name:" />
    <TextBox x:Name="Name" Style="{StaticResource NameTextBoxStyle}" />
    <StackPanel Style="{StaticResource MessageStackPanelStyle}">
    <TextBlock Text="Message:" />
    <TextBox x:Name="Message" Style="{StaticResource MessageTextBoxStyle}" />
    </StackPanel>
    <StackPanel>
    <TextBlock Text="To prevent automated submissions please enter the text displayed in the image below" Style="{StaticResource SubmissionTextStyle}" />
    <StackPanel x:Name="Captcha" Style="{StaticResource SubmissionStackPanelStyle}">
    <TextBox x:Name="CaptchaText" Style="{StaticResource CaptchaTextBoxStyle}" />
    </StackPanel>
    <Button x:Name="SubmitMessage" Style="{StaticResource SubmitButtonStyle}" />
    </StackPanel>
    </Border>
    </navigation:Page>
```

Because you ultimately want this contact page to provide a way for visitors to send you feedback, you need a mechanism to send an e-mail message to an administrator account. Later on, as the site grows, you may find that messages should be routed to different mailboxes depending on the reason selected from the ComboBox control. For now, let’s just assume that all messages are sent to the administrator e-mail account. As you may have guessed, you can’t send an e-mail message directly from Silverlight, but you can add the functionality to one of the WCF RIA Services you have created and make use of that method from the Silverlight client. You can, however, send email
