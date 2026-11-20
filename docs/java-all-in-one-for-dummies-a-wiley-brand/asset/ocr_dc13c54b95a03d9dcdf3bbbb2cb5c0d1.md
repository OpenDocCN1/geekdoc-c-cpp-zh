# # Counting backward

No rule says for loops can only count forward. To count backward, you simply have to adjust the three for loop expressions. As usual, the initialization expression specifies the starting value for the counter variable. The test expression uses a greater-than test instead of a less-than test, and the count expression subtracts from the counter variable rather than adding to it.

For example:

```
public class CountDown
{
   public static void main(String[] args)
   {
      for (int count = 10; count >= 1; count--)
      {
         System.out.println(count);
      }
   }
}
```

Run this program, and you see this result in the console window:

```
10
9
8
7
6
5
4
3
2
1
```

If I grew up in the 1960s watching NASA launches religiously, as I did, you'll appreciate this variation of the countdown program:

![](bbox=[0.13, 0.64, 0.2, 0.71])

```
public class LaunchControl
{
   public static void main(String[] args)
   {
      System.out.print(
         "We are go for launch in T minus ");
      for (int count = 10; count >= 0; count--)
      {
         if (count == 8)
         {
            System.out.println
               ("Ignition sequence start!");
         }
         else
         {
            System.out.println(count + "...");
         }
      }
      System.out.println("All engines running!");
   }
}
```