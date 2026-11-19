This line of code will pause the storyboard, and thus stop both the head and leg movements.

Finally, return to the MainPage.xaml page and double click the Resume button. It will take us to the MainPage.xaml.cs, and create a code template for the button. We add two lines of code:

```
private void button1_Click(object sender, RoutedEventArgs e)
{
    resume = -1; // Make arms rotate in the opposite direction
    myStoryboard.Begin();
}
```

The first line of the code (resume = -1; ) will make the arms rotate in the opposite direction, and the second line of code starts the storyboard again and makes the head and leg to move again.

Now, we have completed all parts of the animation, and we can test our phone app using the Visual Studio menu command: Debug -> Start Without Debugging to test the program. Figure 6.26 shows a few screenshots of the animation.

![](bbox=[0.23, 0.37, 0.74, 0.6])

Figure 6.26. Screenshots of the phone app with multiple objects animation.

Windows phone supports both SOAP and RESTful services, and we can easily reimplement our web applications on the Windows Phone template. Figure 6.27 shows a secure messenger Phone app that calls our encryption and decryption service developed in Chapter 6, Section 6.3 and deployed in the ASU Repository of Web Services and Web Applications.