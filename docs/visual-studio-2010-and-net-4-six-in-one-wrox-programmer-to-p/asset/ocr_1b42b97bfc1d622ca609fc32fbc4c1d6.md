# Cancellation

Let's see how cancellation works by setting the CompletionCondition property of the Registration and Travelling activity to True. When you run the workflow, it produces the following output:

```
Conference preparations started
(Body) Pay $1,000 for travelling and hotel
(Body) Pay $1,500 registration fee
(Cancellation) Your registration has not been done
Conference preparations completed
(Confirmation) Enjoy your flight!
```

This output shows that the Registration activity is cancelled and Travelling is confirmed. How can that be? Both the Registration and the Travelling activities have a Delay activity that suspends them for a while. Travelling resumes after one second and that branch completes at this point. The CompletionCondition of the Parallel activity is evaluated to true, so Registration (it is still suspended) is cancelled. When you change the Delay activities so that Travelling resumes slower, you get the following output:

```
Conference preparations started
(Body) Pay $1,000 for travelling and hotel
(Body) Pay $1,500 registration fee
(Cancellation) Your hotel reservation has not been done
Conference preparations completed
(Confirmation) See you in Vegas!
```

# Compensation

Compensation is not as easy to implement as cancellation because the failure triggering the compensation happens at a point in the workflow where you are outside of CompensableActivity to compensate. You do not even have information about what activities within CompensableActivity are cancelled. Generally, however, a cancelled action does not need compensation (although, in certain cases, it might).

The key to establishing the right compensation model for a concrete workflow is the CompensationToken type. A CompensationToken instance can be set as a result of a CompensableActivity. By checking these tokens, you can make decisions about what activities need to be compensated (and how).

Let's modify the ConferenceWorkflow example to use CompensationToken instances.

Add two variables with the TryCatch scope. Name them registrationToken and travellingToken, and set their types to System.Activities.Statements.CompensationToken. (Select “Browse for Types” from the Variable Type column and drill down to the CompensationToken type in the System.Activities assembly.) Select the Registration and then the Travelling activities, and set their Result property to registrationToken and travellingToken, respectively.