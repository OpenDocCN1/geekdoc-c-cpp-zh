9. Identify and correct errors in the following program:

```
```java
public class Chapter7Ex9
{
   public static void main(String[] args)
   {
      System.out.println(signum(12));
      System.out.println(signum(-11));
      System.out.println(signum(20.5));
      System.out.println(signum(0));
   }

   public static int signum(int x)
   {
      if (x > 0)
         return 1;
      else if (x == 0)
         return 0;
      else
         return -1;
   }
}
```
```

10. Find and correct error(s) in the following method definition:

```
```java
public static void doubleNum(int x)
{
   return 2 * x;
}
```
```

11. Find and correct error(s) in the following method definition:

```
```java
public static int squareNum(double x)
{
   return x * x;
}
```
```

12. Consider the following program:

```
```java
import java.util.*;

public class Chapter7Ex12
{
   static Scanner console = new Scanner(System.in);

   public static void main(String[] args)
   {
      double num1;
      double num2;

      System.out.print("Enter two integers: ");
      num1 = console.nextInt();
      num2 = console.nextInt();
      System.out.println();
   }
}
```
```