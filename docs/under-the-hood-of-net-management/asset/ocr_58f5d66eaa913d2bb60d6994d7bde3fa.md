```
"Full notifications complete");
Thread.Sleep(500);
}
}
```

Listing 6.3: Simple implementation of a WaitForFullGC.

And Listing 6.4 shows how InterpretNotificationStatus might look.

```
private static void InterpretNotificationStatus
(GCNotificationStatus status, string whichOne)
{
    switch (status)
    {
        case GCNotificationStatus.Succeeded:
        {
            Console.WriteLine(whichOne + " raised.");
            break;
        }
        case GCNotificationStatus.Canceled:
        {
            Console.WriteLine(whichOne + " canceled.");
            break;
        }
        case GCNotificationStatus.Timeout:
        {
            Console.WriteLine(whichOne
                + " notification timed out.");
            break;
        }
        case GCNotificationStatus.NotApplicable:
        {
            Console.WriteLine("not applicable.");
            break;
        }
    }
}
```

Listing 6.4: A simple implementation showing how to interpret the notification status.