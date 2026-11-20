# Listing 1-10: Using the synchronized Keyword

```
class CountDownClockSync extends Thread
{
   private int start;
   public CountDownClockSync(int start)
   {
      this.start = start;
   }
   synchronized public void run()
   {
      for (int t = start; t >= 0; t--)
      {
         System.out.println("T minus " + t);
         try
         {
            Thread.sleep(1000);
         }
         catch (InterruptedException e)
         {}
      }
   }
}
```

The two threads' calls to the run method are not interleaved, so the output counts down from 20 to 0 and then counts down a second time from 20 to 0:

T minus 20
T minus 19
T minus 18

And so on, down to

T minus 2
T minus 1
T minus 0
T minus 20
T minus 19
T minus 18

And so on, down to

T minus 2
T minus 1
T minus 0

And so on, down to

T minus 2
T minus 1
T minus 0

![](bbox=[0.11, 0.81, 0.18, 0.9])

The tough part is knowing which methods to synchronize. When I said that any method that updates data can be synchronized, I didn't mean just any method that updates a database. Any method that updates instance variables is at risk — and needs to be synchronized. That's because when two or more threads run a method at the same time, the threads have a common copy of the method's instance variables.