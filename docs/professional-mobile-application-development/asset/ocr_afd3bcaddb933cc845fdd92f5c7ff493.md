# Writing the Code

With the UI completed and wired up, you can now tell your app what you want the Touch event to do when touched. To do this, open the ViewController.m file, and add the following method:

```
- (IBAction)btnChangeText_click:(id) sender {
    NSString* newText = @"My new text";
    lblChangeMe.text = newText;
    NSLog(newText);
}
```

This code defines a new string, sets the label text to the new string, and then logs the new string to the event viewer. If you followed the steps correctly, your app should look similar to Figure 7-33 in your iOS Simulator, and you should see a log file similar to Figure 7-34 in the output window of xCode.

![](bbox=[0.09, 0.38, 0.28, 0.68])

FIGURE 7-33: Completed Hello World iOS app

![](bbox=[0.38, 0.51, 0.8, 0.69])

FIGURE 7-34: Output of the Hello World app

Like all Hello World-type apps, the intention was to give you an idea of the project structure and basic interaction between the UI and code. To build upon this, the next section tackles a more complex native iOS app.

# BUILDING THE DERBY APP IN IOS

The idea of the Derby App is to build the same app over all of the mobile platforms covered in this book. The iOS version is very similar to the other versions that you have built thus far or will build in future chapters.