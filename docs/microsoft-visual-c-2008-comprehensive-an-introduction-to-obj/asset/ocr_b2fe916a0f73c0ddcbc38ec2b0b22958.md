Each customer's timeWaited value is added to totalTime so that an average waiting time can be calculated at the end of the simulation.

```
const int MINUTES = 10;
const int CUSTS = 4;
Random RandomClass = new Random();
int random;
int minute;
int customerBeingServed;
int timeWaited;
double totalTime = 0;
```

+   3. Execute a loop for the number of minutes designated for the simulation. Within the loop, obtain a random number of customers entering the line in that minute. Send the queue, the number of customers, and the minute the customer enters the line to a method that adds customers to the line.
+   
+   for(minute = 1; minute < MINUTES; ++minute)
+   {
+       random = RandomClass.Next(0, CUSTS);
+       AddCustomersToQueue(aQueue, random, minute);
+   }

+   4. Continuing within the for loop, display the current minute. Then, if at least one customer is in the queue, remove the customer's minute of entry from the queue and calculate the time waited. Display the waiting time and add it to a total so an average can be calculated at the end of the simulation.
+   
+   Console.WriteLine("Minute {0}", minute);
+   if(aQueue.Count != 0)
+   {
+       customerBeingServed = (int)aQueue.Dequeue();
+       timeWaited = minute - customerBeingServed;
+       Console.WriteLine(" Customer being served waited {0} minutes", timeWaited);
+       totalTime += timeWaited;
+   }

+   5. Display the number of customers left in line, and end the for loop with a curly brace.
+   
+   Console.WriteLine(" Customers in line: {0}", aQueue.Count);
+   }

+   6. At the end of the simulation, display the number of customers left in line. Assume that the line is then closed, but that the remaining customers will be served. While the queue's Count property remains greater than 0, remove a customer from the line, calculate the waiting customer's time in line, display it, add it to the total time, and increase the time