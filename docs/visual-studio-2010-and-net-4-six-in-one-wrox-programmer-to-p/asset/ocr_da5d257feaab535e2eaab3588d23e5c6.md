Drop a Throw activity into the Conference Preparations Sequence after the Registration and Travelling activity. Set its Exception property to New System.InvalidOperationException(). This activity will raise an exception.

> Here, the System.InvalidOperationException is used just for demonstration purposes to mimic a business exception. In real workflows, always define your own exception types and raise them to signal failures your workflow is prepared to handle.

Now, click the “Add new catch” link in the Catches section of the TryCatch activity, then set the Exception field to System.InvalidOperationException by browsing for this type. This will catch the exception you raise with the Throw activity. Drop a Sequence activity to this Catch block, and then add two If activities to this Sequence. Set the Condition properties of the two If activities to Not registrationToken Is Nothing and Not travellingToken Is Nothing, respectively. Add one Compensate activities to the Then blocks, and set their Target property to registrationToken and travellingToken, respectively.

![](bbox=[0.53, 0.3, 0.93, 0.7])

The Catches block of TryCatch should be similar to the one shown in Figure 11-18.

Set the Duration property of the Delay activities embedded into Registration and Travelling, so that the one for the Registration is 2 seconds, the one for Travelling is 1 second. Run the application, and you receive the following output:

```
Conference preparations started
(Body) Pay $1,000 for traveling and hotel
(Body) Pay $1,500 registration fee
(Cancellation) Your registration has not been done
(Compensation) $800 travelling and hotel fee paid back
Conference preparations completed
```

# What happened?

Because the CompletionCondition property of the Conference Preparations activity is set to True, the Travelling activity finishes before Registration and causes it to be cancelled.

FIGURE 11-18: The Catches block after adding Compensate activities