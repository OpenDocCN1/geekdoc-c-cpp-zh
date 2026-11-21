```
deadLetterQueue="Custom"
customDeadLetterQueue=".net.msmq://localhost/private/
ServiceModelSamples"
timeToLive="00:00:02"/>
</netMsmqBinding>
```

# (A) What is a poison message?

A poison message is a message which is read again and again but due to some reason the message is not processed. This activity can go on forever. NetMsmqBinding supports detection of such kind of message and can be handled in several ways depending on application.