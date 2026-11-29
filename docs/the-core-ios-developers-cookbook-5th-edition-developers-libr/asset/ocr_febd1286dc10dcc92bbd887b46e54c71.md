# # Alerting the User

At times, you need to grab your user's attention. New data might arrive or some status might change. You might want to tell your user that there's going to be a wait before anything more happens—or that the wait is over and it's time to come back and pay attention. iOS offers many ways to provide such a heads-up to the user: from alerts and progress bars to audio pings. In this chapter, you'll discover how to build these indications into your applications and expand your user-alert vocabulary. You'll see real-life examples that showcase these classes and discover how to make sure your user pays attention at the right time.

# ## Talking Directly to Your User through Alerts

Alerts speak to your user. Members of the UIAlertView and UIActionSheet classes pop up or scroll in above other views to deliver their messages. These lightweight classes add two-way dialog to your apps. Alerts visually “speak” to users and can prompt them to reply. You present your alert, get user acknowledgment, and then dismiss the alert to move on with other tasks.

If you think that an alert is nothing more than a message with an attached OK button, think again. Alert objects provide incredible versatility. You can build progress indicators, allow for text input, make queries, and more. In this chapter’s recipes, you’ll see how to create a wide range of useful alerts that you can use in your own programs, using the system-supplied alerts as well as some custom ones.

# ## Building Simple Alerts

To create alerts, allocate a UIAlertView object. Initialize it with a title and an array of button titles. The title is an NSString, as are the button titles. In the button array, each string represents a single button that should be shown.

The method snippet shown here creates and displays the simplest alert scenario. It shows a message with a single OK button. The alert doesn’t bother with delegates or callbacks, so its lifetime ends when the user taps a button: